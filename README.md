# ALMRun-rs

**非官方 Rust 复刻版 · Windows x64 · v0.1.2 试用版**

按下 **Alt + R**，在英文输入模式下键入 `jsb`，选中记事本并回车。ALMRun-rs 用一个常驻托盘的小窗口搜索和启动程序，也可以打开文件、目录或运行自定义命令。

行为参考 [chenall/ALMRun](https://github.com/chenall/ALMRun) 的 [V2.0 · 563ee01ef3ba](https://github.com/chenall/ALMRun/tree/563ee01ef3ba3485227615078be741270da445e9)。迁移过程中使用了 [rust-anything](https://github.com/erkamyaman/rust-anything) 对照原版行为。本项目独立维护，未经原项目官方背书。

![输入 jsb，ALMRun-rs 找到 Windows 记事本](screenshots/search.png)

<details>
<summary>查看参数配置和插件管理截图</summary>

### 参数配置

按 **Alt + C** 修改热键、窗口行为和匹配方式。若只想匹配开头，可将「匹配方式」改为 1。

![参数配置窗口，显示默认热键与搜索选项](screenshots/settings.png)

### 插件管理

点击主窗口的「插件」→「启用 / 禁用插件」，查看或切换随包提供的命令示例和鼠标手势插件。

![插件管理窗口，cmdsample 和 gesture 均已启用](screenshots/plugins.png)

</details>

## 下载与首次运行

如果输入 `jsb` 时出现中文候选词，先按 Esc 取消组词，再切到英文输入并重新键入。使用微软拼音时，可尝试按一次 Shift 切换。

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

## 使用 Everything 查找本机文件

1. 安装 [Everything](https://www.voidtools.com/downloads/) 标准版，启用 Everything 服务并启动桌面客户端。首次使用先等索引建立。Lite 版不支持这里用到的 IPC 接口。
2. 按 **Alt + C**，确认勾选「Everything 搜索」。按 **Alt + R** 唤出后，以英文半角 `e:` 开头输入文件名，例如 `e:会议记录.txt`。带 `[E]` 的结果来自 Everything。
3. 不加前缀时，默认输入至少 4 个字符且本地匹配不足 4 项才补充搜索，范围是 EXE、LNK、BAT 和 CMD。停止输入约半秒后开始查询。

搜索词中的空格不会变成程序参数。若要传递参数，选中结果后按 **Tab**，光标会移到 `>>` 之后。输入参数并回车，或用 ↑ / ↓ 调取历史参数。

## 与原版的差异

- Rust 实现 Win32 窗口、命令管理和检索，SQLite FTS5 建索引。使用 rust-pinyin 生成首字母和多音字组合，读音覆盖、候选排序可能与原版不同。
- 包含 Rust 编写的 cmdsample 示例和 gesture 手势扩展，以及 LuaJIT 脚本入口 `LuaEx/ALMRun.lua`。可在「插件」中管理扩展。未承诺原版全部插件 ABI、Lua API 或皮肤兼容。
- 使用系统中文字体，不附送上游皮肤、图标或 Everything。Everything 联动需要另行安装并运行对应软件。第三方组件和许可见 [NOTICE.md](NOTICE.md)。

## 验证范围

以下结果来自 Windows 10 x64 单屏实测，系统缩放 150%。

| 场景 | 实机结果 |
| --- | --- |
| 启动与退出 | 从开始菜单启动后默认隐藏，再次启动唤出同一实例。Alt + R 显示与隐藏，Alt + X 退出。 |
| 查询与运行 | 英文模式输入 `jsb` 或搜索 `notepad` 找到记事本。回车启动，Alt + L 再次运行。无匹配时显示 0 项。 |
| 命令与目录 | Alt + S 打开管理器。新增、修改、重启后查询和删除命令均生效。测试目录中的命令文件可被索引。 |
| 配置与数据 | Alt + C 打开配置。「仅显示前十项」保存后重启仍生效。SQLite 完整性检查返回 `ok`。 |
| 扩展 | 正常模式加载 cmdsample 和 gesture，安全模式跳过两者。Lua 编辑器执行断言成功。 |
| Everything | 使用 1.4.1.1032 x64，验证前缀查询、自动补充、中文及含空格的文件名，并实际执行搜索到的测试命令。 |
| 托盘与系统集成 | 展开托盘并点击图标可唤出主窗口。「发送到」能打开命令属性页。启动项可注册、按登记命令隐藏启动并取消。 |
| 手势与扩展 | 在记事本内按住右键向右拖动，成功触发已绑定的测试命令。另用原版 v2.2609.1409 的 cmdsample 和 gesture DLL 验证加载，示例插件能返回记事本命令。 |
| 权限 | 普通运行与「以管理员身份运行」分别得到标准和高完整性级别。 |

测试机未连接第二台显示器。多屏切换、实际重启登录、交互式 UAC 确认、其他第三方扩展和长期稳定性仍待验证。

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
