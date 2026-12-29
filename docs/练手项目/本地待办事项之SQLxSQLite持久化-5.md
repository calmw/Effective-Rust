# 本地待办事项续篇：用 SQLx 和 SQLite 持久化

沿用[内存版 Axum REST API](本地待办事项之AxumRESTAPI-4.md)的 `todo-api` 项目。继续支持 `POST /tasks`、`GET /tasks` 和 `PATCH /tasks/{id}/done`。保留成功状态码、JSON 字段、标题校验、任务不存在时的错误和重复标记完成的行为。任务会保存到指定的 SQLite 文件，重启服务时用同一个文件就能继续读取。原 CLI 的 JSON 文件仍由 CLI 管理。

## 第一步：添加依赖和建表迁移

保留上一版的依赖，再执行：

```bash
cargo add sqlx@0.8.6 --no-default-features --features runtime-tokio,sqlite,migrate,macros
cargo add --dev tempfile@3
```

在项目根目录创建 `migrations/0001_create_tasks.sql`：

```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    done INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1))
);
```

迁移是按版本维护的数据库结构变更。首次启动时 SQLx 建表，并在 `_sqlx_migrations` 记录已执行版本。再次启动会跳过已成功执行的迁移。需要加列或索引时新增下一个编号的迁移，避免修改已经应用的文件。SQLite 用整数存储布尔状态，读取时 SQLx 将其解码为 Rust `bool`。这里显式使用 `AUTOINCREMENT` 保留已提交的 ID 历史，为将来加入删除功能做准备。

在项目根目录新建 `build.rs`，让迁移目录变化触发重新编译。参见 [SQLx migrate! 文档](https://docs.rs/sqlx/0.8.6/sqlx/macro.migrate.html)。

```rust,ignore
fn main() {
    println!("cargo:rerun-if-changed=migrations");
}
```

## 第二步：用连接池替代内存列表

用下列代码替换 `src/lib.rs`。接口继续由 Axum 提取路径和请求体，SQLx 负责读写。SQLite 的整数 ID 是有符号 64 位整数。路径仍接受 `u64`，超过 SQLite 可表示范围时按「任务不存在」处理。

```rust,ignore
use axum::{
    extract::{rejection::JsonRejection, Path as AxumPath, State},
    http::StatusCode,
    response::{IntoResponse, Response},
    routing::{get, patch},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use sqlx::{sqlite::{SqliteConnectOptions, SqlitePoolOptions}, SqlitePool};
use std::{error::Error, path::Path};

#[derive(Serialize, sqlx::FromRow)]
struct Task {
    id: i64,
    title: String,
    done: bool,
}

#[derive(Deserialize)]
struct CreateTask {
    title: String,
}

#[derive(Serialize)]
struct ErrorBody {
    error: &'static str,
}

struct ApiError(StatusCode, &'static str);

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        (self.0, Json(ErrorBody { error: self.1 })).into_response()
    }
}

fn internal_error(error: sqlx::Error) -> ApiError {
    eprintln!("数据库操作失败：{error}");
    ApiError(StatusCode::INTERNAL_SERVER_ERROR, "无法更新或读取任务")
}

fn not_found() -> ApiError {
    ApiError(StatusCode::NOT_FOUND, "任务不存在")
}

pub async fn open_database(path: &Path) -> Result<SqlitePool, Box<dyn Error>> {
    let options = SqliteConnectOptions::new().filename(path).create_if_missing(true);
    let pool = SqlitePoolOptions::new().max_connections(4).connect_with(options).await?;
    sqlx::migrate!("./migrations").run(&pool).await?;
    Ok(pool)
}

pub fn app(pool: SqlitePool) -> Router {
    Router::new()
        .route("/tasks", get(list_tasks).post(create_task))
        .route("/tasks/{id}/done", patch(complete_task))
        .with_state(pool)
}

async fn create_task(
    State(pool): State<SqlitePool>,
    payload: Result<Json<CreateTask>, JsonRejection>,
) -> Result<(StatusCode, Json<Task>), ApiError> {
    let Json(payload) = payload.map_err(|_| {
        ApiError(StatusCode::BAD_REQUEST, "请求体必须是包含 title 字符串的 JSON")
    })?;
    let title = payload.title.trim();
    if title.is_empty() {
        return Err(ApiError(StatusCode::BAD_REQUEST, "标题不能为空"));
    }
    let task = sqlx::query_as::<_, Task>(
        "INSERT INTO tasks (title) VALUES (?) RETURNING id, title, done",
    )
    .bind(title)
    .fetch_one(&pool)
    .await
    .map_err(internal_error)?;
    Ok((StatusCode::CREATED, Json(task)))
}

async fn list_tasks(State(pool): State<SqlitePool>) -> Result<Json<Vec<Task>>, ApiError> {
    let tasks = sqlx::query_as::<_, Task>("SELECT id, title, done FROM tasks ORDER BY id")
        .fetch_all(&pool)
        .await
        .map_err(internal_error)?;
    Ok(Json(tasks))
}

async fn complete_task(
    State(pool): State<SqlitePool>,
    AxumPath(id): AxumPath<u64>,
) -> Result<Json<Task>, ApiError> {
    let id = i64::try_from(id).map_err(|_| not_found())?;
    let task = sqlx::query_as::<_, Task>(
        "UPDATE tasks SET done = 1 WHERE id = ? RETURNING id, title, done",
    )
    .bind(id)
    .fetch_optional(&pool)
    .await
    .map_err(internal_error)?
    .ok_or_else(not_found)?;
    Ok(Json(task))
}
```

`?` 是 SQL 参数占位符，`.bind(...)` 将用户输入作为数据传递。带引号的标题可以正常保存，SQL 字符串本身保持固定。占位符用于值，不能代替表名或排序列名。这里用 `query_as` 在执行时映射列，编译时不需要连接数据库。`RETURNING` 在同一条语句里返回写入后的任务，`fetch_optional` 用于区分没有该 ID 与数据库操作失败。参见 [SQLx query 文档](https://docs.rs/sqlx/0.8.6/sqlx/fn.query.html)。

## 第三步：启动、停止、重新打开同一数据库

用下面代码替换 `src/main.rs`：

```rust,ignore
use std::{error::Error, path::PathBuf};

#[tokio::main(flavor = "current_thread")]
async fn main() -> Result<(), Box<dyn Error>> {
    let path = std::env::args_os().nth(1)
        .map(PathBuf::from)
        .unwrap_or_else(|| PathBuf::from("todos.sqlite"));
    let pool = todo_api::open_database(&path).await?;
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;
    axum::serve(listener, todo_api::app(pool)).await?;
    Ok(())
}
```

在项目目录执行 `cargo run -- practice.sqlite`。用另一个终端发请求：

```bash
curl -i -H 'Content-Type: application/json' \
  -d '{"title":"写 SQLite 测试"}' http://127.0.0.1:3000/tasks
curl -i -X PATCH http://127.0.0.1:3000/tasks/1/done
```

空数据库中的新任务 ID 为 1。如果练习文件已有任务，请用新增响应里的 ID。按 `Ctrl+C` 停止服务，在同一个目录再次运行 `cargo run -- practice.sqlite`，执行 `curl -i http://127.0.0.1:3000/tasks`，应看到原任务仍在且 `done` 为 `true`。

## 第四步：用临时数据库测试重开与接口行为

用下面的代码替换上一版 `tests/tasks.rs`。每个测试创建自己的数据库文件，通过 Tower 直接调用路由，无需监听端口。

```rust,ignore
use axum::{
    body::{to_bytes, Body},
    http::{Request, StatusCode},
    Router,
};
use serde_json::{json, Value};
use tower::ServiceExt;

async fn send(app: &Router, method: &str, path: &str, body: Option<Value>) -> (StatusCode, Value) {
    let mut request = Request::builder().method(method).uri(path);
    if body.is_some() {
        request = request.header("content-type", "application/json");
    }
    let response = app.clone().oneshot(request.body(
        body.map_or_else(Body::empty, |body| Body::from(body.to_string()))
    ).unwrap()).await.unwrap();
    let status = response.status();
    let bytes = to_bytes(response.into_body(), 64 * 1024).await.unwrap();
    (status, serde_json::from_slice(&bytes).unwrap())
}

#[tokio::test]
async fn tasks_survive_reopening_the_database() {
    let dir = tempfile::tempdir().unwrap();
    let path = dir.path().join("tasks.sqlite");
    let pool = todo_api::open_database(&path).await.unwrap();
    let app = todo_api::app(pool.clone());
    assert_eq!(send(&app, "GET", "/tasks", None).await, (StatusCode::OK, json!([])));

    let title = "Alice's task";
    let (status, created) = send(&app, "POST", "/tasks", Some(json!({"title": title}))).await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(created, json!({"id":1, "title":title, "done":false}));
    let expected = json!({"id":1, "title":title, "done":true});
    for _ in 0..2 {
        assert_eq!(send(&app, "PATCH", "/tasks/1/done", None).await,
            (StatusCode::OK, expected.clone()));
    }
    drop(app);
    pool.close().await;

    let reopened = todo_api::open_database(&path).await.unwrap();
    let app = todo_api::app(reopened);
    assert_eq!(send(&app, "GET", "/tasks", None).await,
        (StatusCode::OK, json!([expected])));
    let (status, next) = send(&app, "POST", "/tasks", Some(json!({"title":"下一项"}))).await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(next["id"], 2);
}

#[tokio::test]
async fn keeps_bad_request_and_not_found_behavior() {
    let dir = tempfile::tempdir().unwrap();
    let pool = todo_api::open_database(&dir.path().join("tasks.sqlite")).await.unwrap();
    let app = todo_api::app(pool);
    for body in [json!({"title":"  "}), json!({"title": 3})] {
        let (status, body) = send(&app, "POST", "/tasks", Some(body)).await;
        assert_eq!(status, StatusCode::BAD_REQUEST);
        assert!(body["error"].is_string());
    }
    assert_eq!(send(&app, "PATCH", "/tasks/99/done", None).await,
        (StatusCode::NOT_FOUND, json!({"error":"任务不存在"})));
    assert_eq!(send(&app, "GET", "/tasks", None).await, (StatusCode::OK, json!([])));
}
```

运行 `cargo test`。第一个测试关闭原连接池并重新打开文件，验证迁移可重复启动、任务内容与完成状态已落盘，而且 ID 继续递增。标题中的单引号也覆盖了参数绑定的实际用法。

## 常见错误

- 使用内存数据库验证重启持久化。测试需要使用真实文件，并让第二个连接池打开同一文件。
- 切换工作目录后仍使用相对路径，导致误开一个新库。可以给程序传入明确的 SQLite 文件路径。
- 拼接标题或 ID 到 SQL 字符串。将它们作为参数绑定，并验证特殊字符能原样保存。
- 先查任务再另发更新语句。单条 `UPDATE ... RETURNING` 就能更新并判断任务是否存在。
- 依赖 SQLite 默认输出顺序。要保留列表的稳定顺序，显式使用 `ORDER BY id`。

## 练习

1. 新增 `0002` 迁移添加索引，复用已有数据库启动并验证原任务仍在。
2. 使用 `DELETE ... WHERE id = ?` 加入删除接口，测试删去最大 ID 后新增任务也不会重用它。
3. 增加 `GET /tasks?done=false`，绑定过滤值并测试省略参数仍返回完整列表。
