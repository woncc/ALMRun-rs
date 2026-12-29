# ALMRun-rs

**非官方 Rust 复刻版 · Windows x64 · v0.1.0 试用版**

按下 **Alt + R**，输入 `jsb`，选中记事本并回车。ALMRun-rs 用一个常驻托盘的小窗口搜索和启动程序，也可以打开文件、目录或运行自定义命令。

行为参考 [chenall/ALMRun](https://github.com/chenall/ALMRun) 的 [V2.0 · 563ee01ef3ba](https://github.com/chenall/ALMRun/tree/563ee01ef3ba3485227615078be741270da445e9)。迁移过程中使用了 [rust-anything](https://github.com/erkamyaman/rust-anything) 对照原版行为。本项目独立维护，未经原项目官方背书。

![Surface Pro 3 试用版实机图，输入 jsb 找到记事本](surface-jsb-14b28eba.png)

*Surface Pro 3 原生 Windows 试用版实机图。已去除两处旧图标。公开构建使用独立图标和系统字体，示例命令文案也有调整。*

## 下载与首次运行

[最新 Release](https://github.com/woncc/ALMRun-rs/releases/latest) · [Windows x64 ZIP](https://github.com/woncc/ALMRun-rs/releases/latest/download/ALMRun-rs-windows-x64.zip) · [SHA-256](https://github.com/woncc/ALMRun-rs/releases/latest/download/ALMRun-rs-windows-x64.zip.sha256)

1. 下载同一版本的 ZIP 和校验文件。在 PowerShell 运行下列命令，对照两行中的哈希值。
2. 确认一致后，把整个 `ALMRun` 目录解压到可写位置，双击 `ALMRun.exe`。默认隐藏启动，可按 Alt + R 或点击托盘图标。
3. 输入名称、拼音首字母或路径片段，用 ↑ ↓ 选择，Enter 运行。Tab 可输入参数。Esc 依次取消参数、清空查询或隐藏窗口。
4. 点「添加」录入命令，或拖入程序文件。用「管理」维护命令及目录扫描规则，用「配置」调整快捷键。若全局热键冲突，从托盘打开窗口后修改。

```powershell
(Get-FileHash .\ALMRun-rs-windows-x64.zip -Algorithm SHA256).Hash
Get-Content .\ALMRun-rs-windows-x64.zip.sha256
```

| 默认热键 | 操作 |
| --- | --- |
| Alt + R | 显示或隐藏 |
| Alt + L | 再次执行上一条命令 |
| Alt + C | 打开配置 |
| Alt + S | 管理命令 |
| Alt + X | 退出程序 |
| Insert / F2 / F5 | 在主窗口添加、编辑或刷新 |

配置和使用记录保存在程序旁的 `config/` 中，包括 `ALMRun.ini` 和 `almrun.db`。升级前请退出并备份整个目录。首次试用请用独立目录，避免直接覆盖原版数据。脚本和 DLL 以当前用户权限运行，只加载可信扩展。

## 与原版的差异

- Rust 实现 Win32 窗口、命令管理和检索，SQLite FTS5 建索引。使用 rust-pinyin 生成首字母和多音字组合，读音覆盖、候选排序可能与原版不同。
- 包含 Rust 编写的 cmdsample 示例和 gesture 手势扩展，以及 LuaJIT 脚本入口 `LuaEx/ALMRun.lua`。可在「插件」中管理扩展。未承诺原版全部插件 ABI、Lua API 或皮肤兼容。
- 使用系统中文字体，不附送上游皮肤、图标或 Everything。Everything 联动需要另行安装并运行对应软件。第三方组件和许可见 [NOTICE.md](NOTICE.md)。

## 验证范围

本地 macOS 和 Wine 下的 Windows x64 测试程序均通过 12 项核心测试，覆盖首字母与多音字、匹配模式、目录过滤、旧格式导入、参数处理、SQLite 事务回滚、FTS 检索及排序。本机还用 Wine 验证了 Windows GNU x64 包启动、输入 `jsb` 匹配记事本、正常退出和数据库完整性。GitHub Actions 使用 MSVC 构建。上方实机图来自较早的试用构建。尚未在原生 Windows 上完整回归当前发行包、多屏高 DPI、第三方扩展与长期运行。

## 编译与发布

使用 Windows x64、Visual Studio 2022 的 C++ 桌面开发工具和 Windows SDK、Rust stable MSVC（支持 Rust 2024）及 Python 3.9+。在 x64 Native Tools 命令提示符内执行以下命令。SQLite 和 LuaJIT 随依赖构建。

```bat
rustup target add x86_64-pc-windows-msvc
set "RUSTFLAGS=--remap-path-prefix=%USERPROFILE%=C:\build"
cargo test --locked --workspace --target x86_64-pc-windows-msvc
cargo build --locked --release --workspace --target x86_64-pc-windows-msvc
python package.py
```

从 `dist/` 取出 ZIP 与同名 `.sha256` 文件。打包脚本按清单收集主程序、两个插件、Lua 入口、说明与依赖许可，检查 PE 架构和 ZIP 完整性。

分支推送及 PR 触发 [Windows CI](.github/workflows/ci.yml)。维护者核对 Cargo 版本和测试结果后，推送形如 `v0.1.0` 的新标签。[发布工作流](.github/workflows/release.yml) 会在 Windows 上重新测试和打包，校验通过后创建 GitHub Release，再匿名下载并比对文件。请勿重用已发布的标签。
