# lxpf

流星语言的**平台原语薄层（L0）**：把窗口、输入事件、送帧、字体、剪贴板、文件对话框、无障碍、系统图像/OCR、子进程与 PTY 等操作系统能力封装成 `lx` 可直接调用的接口。

它不提供控件、布局或编辑器逻辑，只负责“和系统打交道”；界面框架见 [`lxui`](https://github.com/wangmingfa/lxui)，桌面编辑器见 [`linc`](https://github.com/wangmingfa/linc)。

> 本仓库由 [`wangmingfa/liuxing-lang`](https://github.com/wangmingfa/liuxing-lang) 的 `packages/lxpf` 拆分而来；完整设计稿仍维护在主仓库 `docs/design/`。

## 亮点

- **纯 lx 接口 + 薄 C shim**：所有平台能力以 `lx` 模块暴露，底层按平台实现，不引入额外运行时。
- **macOS 原生体验**：窗口与多窗口/悬浮面板、键盘/鼠标/滚轮/IME、原生菜单与退出事件、高 DPI 送帧、指针样式切换。
- **字体与图形能力**：系统字体度量、字形光栅化（含彩色 emoji）、系统剪贴板、文件对话框、图像解码与系统 OCR。
- **高性能呈现**：支持整帧 RGBA 上传和按脏区增量上传，多窗口统一事件轮询并合并高频移动事件。
- **桌面应用基础设施**：双向管道子进程与伪终端（PTY），支撑 LSP、内置终端、插件与 SSH 远程；提供文件监视元数据与日志接口。
- **跨平台分层设计**：接口按平台能力统一抽象；目前 macOS 能力完整，Linux / Windows 逐步补齐。

## 在项目中引用

在你的 `lx` 项目根目录 `lx.toml` 的 `[deps]` 中加入：

```toml
[deps]
lxpf = { git = "https://github.com/wangmingfa/lxpf.git", rev = "0b79dd67c377aa4cde9ef7634ea3c07fd75f99f4" }
```

也可以引用本地目录：

```toml
[deps]
lxpf = { path = "../lxpf" }
```

- `lxpf` 的 `[[ffi]]` 声明、平台源文件与 macOS 链接参数（Cocoa / ApplicationServices / CoreText 等）由包清单随依赖自动下发，入口包无需重复声明 `[[ffi]]`。
- 建议用 `rev` 锁定提交号，避免上游更新影响已有项目。
- 只依赖 `lxui` 的应用通常不需要直接声明 `lxpf`：`lxui` 会作为传递依赖自动带入。

## 快速开始

需要 `PATH` 上有 `lx` 编译器（安装方式见[主仓 README](https://github.com/wangmingfa/liuxing-lang#安装-lx)），或设置 `LX_BIN=/path/to/lx`。

```sh
# 运行平台原语冒烟示例（macOS 会短暂创建窗口）
lx run examples/platform_demo/main.lx
```

在代码中按模块引用，例如：

```lx
use lxpf::window::window_create
use lxpf::window::window_destroy
use lxpf::input::wait_event
use lxpf::input::EVENT_QUIT
use lxpf::present::present_frame_rgba

let window = window_create(title = "Demo", width = 320, height = 200)
let ev = wait_event(window, 16)
// 渲染得到 RGBA 位图后：
// present_frame_rgba(window, &pixels[..], width, height, width * 4)
let _ = window_destroy(window)
```

## 文档

- [lxui 设计稿](https://github.com/wangmingfa/liuxing-lang/blob/main/docs/design/流星语言lxui设计-v1.md)（含平台层与字体/光栅化设计）
- [Winc 复刻设计稿](https://github.com/wangmingfa/liuxing-lang/blob/main/docs/design/流星语言Winc复刻设计-v1.md)（窗口、终端、远程等上层用法）
- `examples/platform_demo/`：平台原语冒烟示例；`examples/window_e2e/`（位于 lxui 仓库）：真实窗口与独立面板验证示例。

## 未来规划

- 补齐 Linux / Windows 平台实现：窗口、输入、字体、剪贴板、对话框与图形后端，摆脱目前非 macOS 的 stub 状态。
- 接入系统无障碍能力（NSACCESSIBILITY / AT-SPI / UIA），完善屏幕阅读器与键盘导航支持。
- 扩展跨平台图像解码与 OCR，并持续优化多窗口事件调度、脏区送帧与输入延迟。
- 完善子进程沙箱、PTY 与文件监视能力，为 LSP、终端、插件系统和远程开发提供更稳的底座。

## 相关仓库

- [liuxing-lang](https://github.com/wangmingfa/liuxing-lang)：`lx` 语言、编译器与文档
- [lxui](https://github.com/wangmingfa/lxui)：纯 lx UI 框架
- [linc](https://github.com/wangmingfa/linc)：用流星语言实现的桌面代码编辑器
