# CLI 日志分析器续篇：用 egui 和 eframe 加桌面界面

沿用[目录扫描续篇](CLI日志分析器之目录扫描-5.md)的 `log-analyzer`。这次增加第二个程序入口，桌面窗口支持输入文件或目录、填写可选正则、查看各级别计数。CLI 和窗口调用同一个分析函数，所以嵌套目录、`.log.gz` 和读取错误仍由原有代码处理。

## 第一步：把分析入口移到库里

将上一版 `src/main.rs` 的 `discover_logs` 函数**原样移到** `src/lib.rs`，并把以下导入合并到库文件顶部。已有的导入只写一次。

```rust,ignore
use globset::{Glob, GlobSetBuilder};
use std::{error::Error, fs};
use walkdir::WalkDir;
```

在 `src/lib.rs` 追加以下公共入口。库中原来的 `summarize_file` 和 `summarize_files_filtered` 继续负责 gzip 解压、逐行筛选和合并。这里先编译一次正则，再展开目录并传入匹配器。

```rust,ignore
pub fn analyze(inputs: &[PathBuf], pattern: Option<&str>) -> Result<Counts, Box<dyn Error>> {
    let pattern = pattern.map(Regex::new).transpose().map_err(|error| {
        io::Error::new(io::ErrorKind::InvalidInput, format!("无效正则：{error}"))
    })?;
    let files = discover_logs(inputs)?;
    Ok(summarize_files_filtered(&files, pattern.as_ref())?)
}
```

CLI 只保留 Clap 参数和输出。用下面代码替换 `src/main.rs`，原有退出码和输出格式保持不变：

```rust,ignore
use clap::Parser;
use std::{error::Error, path::PathBuf, process::ExitCode};

#[derive(Parser)]
struct Args {
    #[arg(required = true, value_name = "文件或目录")]
    paths: Vec<PathBuf>,
    #[arg(long, value_name = "正则")]
    pattern: Option<String>,
}

fn run() -> Result<(), Box<dyn Error>> {
    let args = Args::parse();
    for (level, count) in log_analyzer::analyze(&args.paths, args.pattern.as_deref())? {
        println!("{level} {count}");
    }
    Ok(())
}

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(error) => {
            eprintln!("{error}");
            ExitCode::FAILURE
        }
    }
}
```

先运行 `cargo test`，确认原有 CLI 测试仍通过。增加第二个二进制后，可以用 `cargo run --bin log-analyzer -- sample.log` 指定 CLI 入口。

## 第二步：添加桌面窗口

本篇使用 eframe 0.36 的 `App::ui`。执行 `cargo add eframe@0.36.2`，并创建 `src/bin/log-analyzer-gui.rs`。更早版本的 `App::update` 签名与这里不同。参见 [eframe App 文档](https://docs.rs/eframe/0.36.2/eframe/trait.App.html)和仓库的 [egui 指南](../桌面应用/egui/README.md)。

```rust,ignore
use eframe::egui;
use log_analyzer::{analyze, Counts};
use std::{path::PathBuf, sync::mpsc::{self, Receiver, TryRecvError}};

type Report = Result<Counts, String>;

#[derive(Default)]
struct AnalyzerApp {
    path: String,
    pattern: String,
    pending: Option<Receiver<Report>>,
    report: Option<Report>,
}

impl AnalyzerApp {
    fn start(&mut self, ctx: egui::Context) {
        let path = PathBuf::from(self.path.trim());
        let pattern = (!self.pattern.is_empty()).then(|| self.pattern.clone());
        let (tx, rx) = mpsc::channel();
        self.pending = Some(rx);
        self.report = None;

        std::thread::spawn(move || {
            let report = analyze(&[path], pattern.as_deref()).map_err(|error| error.to_string());
            let _ = tx.send(report);
            ctx.request_repaint();
        });
    }

    fn receive_report(&mut self) {
        let Some(rx) = &self.pending else { return };
        match rx.try_recv() {
            Ok(report) => self.report = Some(report),
            Err(TryRecvError::Empty) => return,
            Err(TryRecvError::Disconnected) => {
                self.report = Some(Err("Worker stopped without a result.".to_owned()));
            }
        }
        if let Some(Err(message)) = &self.report {
            eprintln!("{message}");
        }
        self.pending = None;
    }
}

impl eframe::App for AnalyzerApp {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        self.receive_report();
        egui::CentralPanel::default().show(ui, |ui| {
            ui.heading("Log analyzer");
            ui.label("Log file or directory");
            ui.text_edit_singleline(&mut self.path);
            ui.label("Regex (optional)");
            ui.text_edit_singleline(&mut self.pattern);

            let busy = self.pending.is_some();
            let can_start = !busy && !self.path.trim().is_empty();
            if ui.add_enabled(can_start, egui::Button::new("Analyze")).clicked() {
                self.start(ui.ctx().clone());
            }
            if self.pending.is_some() {
                ui.spinner();
                ui.ctx().request_repaint_after(std::time::Duration::from_millis(100));
            }

            ui.separator();
            match &self.report {
                Some(Ok(counts)) if counts.is_empty() => {
                    ui.label("No matching log lines.");
                }
                Some(Ok(counts)) => {
                    for (level, count) in counts {
                        ui.label(format!("{level} {count}"));
                    }
                }
                Some(Err(message)) => {
                    ui.label("Analysis failed. Details were written to stderr.");
                    ui.label(egui::RichText::new(message).monospace());
                }
                None => {}
            }
        });
    }
}

fn main() -> eframe::Result {
    eframe::run_native(
        "Log analyzer",
        eframe::NativeOptions::default(),
        Box::new(|_| Ok(Box::new(AnalyzerApp::default()))),
    )
}
```

默认字体可能缺少中文字形，窗口按钮使用英文，完整错误同时写入终端。显示中文路径和错误可参考上面的 egui 指南配置字体。

点击按钮时复制当前输入到工作线程。扫描与解压不占用界面线程，界面用 `try_recv` 非阻塞地收取结果。`request_repaint` 在正常完成后唤醒窗口，较低频率的重绘也能在后台线程意外退出时发现通道关闭。单次运行期间按钮禁用，防止叠加启动任务。

## 第三步：运行并核对结果

执行 `cargo run --bin log-analyzer-gui`。在窗口填写目录扫描续篇准备的样本目录，正则输入 `^ERROR\s`，点击 **Analyze**。预期看到 `ERROR 2`。窗口输入的正则不要带 shell 引号。清空正则并再分析一次，应同时看到 `INFO 1` 和 `ERROR 2`。将正则改成 `[`，应进入错误状态。

## 第四步：测试窗口所用的分析入口

在 `tests/desktop_analysis.rs` 保存下列代码。沿用上一版的 `tempfile` 测试依赖。执行 `cargo test`，无需为测试启动图形窗口。

```rust,ignore
use flate2::{write::GzEncoder, Compression};
use std::{collections::BTreeMap, fs, io::Write};

#[test]
fn analyzes_plain_and_gzip_logs_in_a_directory() {
    let dir = tempfile::tempdir().unwrap();
    let nested = dir.path().join("archive");
    fs::create_dir(&nested).unwrap();
    fs::write(dir.path().join("app.log"), "INFO up\nERROR down\n").unwrap();
    fs::write(dir.path().join("notes.txt"), "ERROR ignored\n").unwrap();
    let mut encoder = GzEncoder::new(
        fs::File::create(nested.join("old.log.gz")).unwrap(),
        Compression::default(),
    );
    encoder.write_all(b"ERROR retry\n").unwrap();
    encoder.finish().unwrap();

    let paths = [dir.path().to_path_buf()];
    let counts = log_analyzer::analyze(&paths, Some(r"^ERROR\s")).unwrap();
    assert_eq!(counts, BTreeMap::from([("ERROR", 2)]));
    assert!(log_analyzer::analyze(&paths, Some("^DEBUG")).unwrap().is_empty());
}

#[test]
fn separates_invalid_patterns_from_io_errors() {
    let dir = tempfile::tempdir().unwrap();
    let missing = [dir.path().join("missing.log")];
    assert!(log_analyzer::analyze(&missing, Some("[")).unwrap_err().to_string().contains("无效正则"));
    assert!(log_analyzer::analyze(&missing, None).unwrap_err().to_string().contains("missing.log"));
}
```

## 常见错误

- 在 `ui()` 中直接扫描目录。界面回调应尽快结束，耗时工作交给后台线程。
- 用阻塞式 `recv()` 等待结果，导致窗口卡住。用 `try_recv()` 检查是否有结果，再按需请求重绘。
- 把 `Box<dyn Error>` 直接跨线程发送。这个类型没有承诺 `Send`，示例在线程内部先转换成 `String`。
- 在每一帧重新编译正则。把编译放到分析入口，点击一次按钮只分析一次。

## 练习

1. 增加清空结果按钮，检查新任务启动时仍会清除旧结果。
2. 给窗口显示本次分析的路径与正则快照，避免编辑输入时把旧结果误认成新条件下的结果。
3. 为目录分析加入并发上限，再测试结果与原有版本一致。桌面入口和 CLI 都通过同一份库代码受益。
