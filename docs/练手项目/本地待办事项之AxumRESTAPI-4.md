# 本地待办事项续篇：用 Axum 写 REST API

继[待办 CLI 的 Clap 续篇](本地待办事项CLI之Clap参数解析-3.md)之后，这次把新增、列表和完成任务三个动作放到 HTTP 接口中。沿用标题去除首尾空白、拒绝空标题、按 ID 更新、重复完成仍然成功的规则。为了聚焦 HTTP，本篇另建一个内存版项目，重启就会清空任务，也不读取原 CLI 的 JSON 文件。

## 第一步：确定接口与状态码

- `POST /tasks` 接收 `{"title":"写测试"}`，返回 `201 Created` 和新任务。
- `GET /tasks` 返回 `200 OK` 和任务数组，初始状态为 `[]`。
- `PATCH /tasks/{id}/done` 将指定任务标记完成，返回 `200 OK` 和更新后的任务。ID 不存在时返回 `404 Not Found`。
- 标题为空或请求体无法解析为标题对象时返回 `400 Bad Request` 和 `{"error":"..."}`。本教程将 Axum 的 JSON 提取错误统一映射为 400。非法路径 ID 由 Axum 的路径提取器处理。

创建项目并添加依赖：

```bash
cargo new todo-api
cd todo-api
cargo add axum@0.8
cargo add tokio@1 --features macros,rt,net
cargo add serde@1 --features derive
cargo add --dev tower@0.5 --features util
cargo add --dev serde_json@1
```

## 第二步：实现共享状态和路由

创建 `src/lib.rs`。先看 `app` 中的方法与路径，再沿各个处理函数读请求输入和返回值。

```rust,ignore
use axum::{
    extract::{rejection::JsonRejection, Path, State},
    http::StatusCode,
    response::{IntoResponse, Response},
    routing::{get, patch},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::sync::{Arc, Mutex};

#[derive(Clone, Serialize)]
struct Task {
    id: u64,
    title: String,
    done: bool,
}

#[derive(Default)]
struct Store {
    last_id: u64,
    tasks: Vec<Task>,
}

type AppState = Arc<Mutex<Store>>;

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

fn internal_error() -> ApiError {
    ApiError(StatusCode::INTERNAL_SERVER_ERROR, "无法更新或读取任务")
}

pub fn app() -> Router {
    Router::new()
        .route("/tasks", get(list_tasks).post(create_task))
        .route("/tasks/{id}/done", patch(complete_task))
        .with_state(AppState::default())
}

async fn create_task(
    State(state): State<AppState>,
    payload: Result<Json<CreateTask>, JsonRejection>,
) -> Result<(StatusCode, Json<Task>), ApiError> {
    let Json(payload) = payload.map_err(|_| {
        ApiError(StatusCode::BAD_REQUEST, "请求体必须是包含 title 字符串的 JSON")
    })?;
    let title = payload.title.trim();
    if title.is_empty() {
        return Err(ApiError(StatusCode::BAD_REQUEST, "标题不能为空"));
    }

    let mut store = state.lock().map_err(|_| internal_error())?;
    let id = store.last_id.checked_add(1).ok_or_else(internal_error)?;
    let task = Task { id, title: title.to_owned(), done: false };
    store.tasks.push(task.clone());
    store.last_id = id;
    Ok((StatusCode::CREATED, Json(task)))
}

async fn list_tasks(State(state): State<AppState>) -> Result<Json<Vec<Task>>, ApiError> {
    let store = state.lock().map_err(|_| internal_error())?;
    Ok(Json(store.tasks.clone()))
}

async fn complete_task(
    State(state): State<AppState>,
    Path(id): Path<u64>,
) -> Result<Json<Task>, ApiError> {
    let mut store = state.lock().map_err(|_| internal_error())?;
    let task = store.tasks.iter_mut().find(|task| task.id == id)
        .ok_or(ApiError(StatusCode::NOT_FOUND, "任务不存在"))?;
    task.done = true;
    Ok(Json(task.clone()))
}
```

`with_state` 将同一份状态交给所有路由。`State` 提取器克隆的是 `Arc` 句柄。分配 ID 与写入任务在同一次加锁期间完成，避免两个请求拿到相同 ID。锁只保护短暂的内存操作，没有跨越 `.await`。返回值拥有自己的数据，响应序列化无需持锁。Axum 0.8 的路径参数使用 `{id}`。参见 [Axum 文档](https://docs.rs/axum/0.8/axum/)。

## 第三步：启动服务并手动请求

将下列代码放入 `src/main.rs`：

```rust,ignore
#[tokio::main(flavor = "current_thread")]
async fn main() -> std::io::Result<()> {
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;
    axum::serve(listener, todo_api::app()).await
}
```

执行 `cargo run`，再打开另一个终端，按顺序运行：

```bash
curl -i http://127.0.0.1:3000/tasks
curl -i -H 'Content-Type: application/json' \
  -d '{"title":"写测试"}' http://127.0.0.1:3000/tasks
curl -i -X PATCH http://127.0.0.1:3000/tasks/1/done
curl -i http://127.0.0.1:3000/tasks
```

在刚启动的服务上，第一条返回空数组，第二条状态为 201，第三条返回 `{"id":1,"title":"写测试","done":true}`，最后一条列表包含这项已完成的任务。用 `Ctrl+C` 结束练习服务。

## 第四步：测试路由和共享状态

将下列代码保存为 `tests/tasks.rs`，运行 `cargo test`。通过 Tower 的 `oneshot` 将请求直接交给实际路由，覆盖方法、路径、提取器、业务逻辑和 JSON 响应，不占用本地端口。每个测试调用一次 `app()` 取得独立状态。参见 [Tower ServiceExt 文档](https://docs.rs/tower/latest/tower/util/trait.ServiceExt.html)。

```rust,ignore
use axum::{
    body::{to_bytes, Body},
    http::{Request, StatusCode},
    Router,
};
use serde_json::{json, Value};
use tower::ServiceExt;

async fn send(app: &Router, method: &str, path: &str, body: Option<&str>) -> (StatusCode, Value) {
    let mut request = Request::builder().method(method).uri(path);
    if body.is_some() {
        request = request.header("content-type", "application/json");
    }
    let response = app.clone().oneshot(
        request.body(Body::from(body.unwrap_or_default().to_owned())).unwrap()
    ).await.unwrap();
    let status = response.status();
    let bytes = to_bytes(response.into_body(), 64 * 1024).await.unwrap();
    (status, serde_json::from_slice(&bytes).unwrap())
}

#[tokio::test]
async fn creates_lists_and_completes_tasks() {
    let app = todo_api::app();
    assert_eq!(send(&app, "GET", "/tasks", None).await, (StatusCode::OK, json!([])));

    let (status, created) = send(&app, "POST", "/tasks", Some(r#"{"title":" 写测试 "}"#)).await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(created, json!({"id": 1, "title": "写测试", "done": false}));
    let (status, second) = send(&app, "POST", "/tasks", Some(r#"{"title":"写文档"}"#)).await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(second["id"], 2);

    let completed = json!({"id": 1, "title": "写测试", "done": true});
    for _ in 0..2 {
        assert_eq!(send(&app, "PATCH", "/tasks/1/done", None).await,
            (StatusCode::OK, completed.clone()));
    }
    assert_eq!(send(&app, "GET", "/tasks", None).await,
        (StatusCode::OK, json!([completed, second])));
}

#[tokio::test]
async fn rejects_invalid_title_and_payload_without_creating_tasks() {
    let app = todo_api::app();
    for payload in [r#"{"title":"  "}"#, r#"{"title":3}"#, "{broken"] {
        let (status, body) = send(&app, "POST", "/tasks", Some(payload)).await;
        assert_eq!(status, StatusCode::BAD_REQUEST);
        assert!(body["error"].is_string());
    }
    assert_eq!(send(&app, "GET", "/tasks", None).await, (StatusCode::OK, json!([])));
}

#[tokio::test]
async fn missing_task_returns_not_found() {
    let app = todo_api::app();
    assert_eq!(send(&app, "PATCH", "/tasks/99/done", None).await,
        (StatusCode::NOT_FOUND, json!({"error": "任务不存在"})));
}
```

## 常见错误

- 在每个 handler 内创建新的 `Store`，导致新增后列表仍为空。通过路由的 `with_state` 注入同一份状态。
- 误以为 ID 是数组下标。用 `iter_mut().find` 根据任务 ID 定位。
- 把 `Json` 放在 handler 参数列表中间。读取请求体的提取器放在最后，并用 `Content-Type: application/json` 发送 JSON。
- 持锁执行网络或数据库的 `.await`。在锁内完成必要的内存操作，拿到结果后释放锁。
- 只比较响应体。状态码与响应体共同构成接口契约，两者都要验证。

## 练习

1. 新增 `GET /tasks/{id}`，测试存在和不存在的 ID。
2. 给列表加 `?done=false` 过滤，用 `Query` 解析参数，测试省略参数仍返回完整列表。
3. 给 `GET /health` 加一个简单的健康状态响应，用仓库里的 [HTTP 健康检查器](HTTP健康检查器.md)检查服务。
4. 实现删除接口并验证删除后不会重用 ID。等内存版测试稳定后，再考虑用 SQLx 和 SQLite 保存任务。
