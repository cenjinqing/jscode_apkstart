# 备份备注（ApkStart）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/RoutineMiku/apkstart |
| 备份仓库 | https://github.com/cenjinqing/jscode_apkstart |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | **11,914**（2026-12-11 查询） |
| 体积 | 16.3 MB（284 个文件） |
| 语言 | JavaScript（Electron 桌面应用） |
| 创建 / 最近推送 | 2026-10-29 / 2026-12-01 |

## 它是做什么的

让 Windows 10/11 x64 **不用传统模拟器**就能跑安卓应用：双击 APK 即安装，自动生成桌面图标，应用以独立窗口运行（可全屏、右键返回、滚轮滑动），并带环境自检修复、窗口尺寸与音量调节。

底层是 **QEMU + android-x86**，运行时（模拟器 + platform-tools + 系统镜像）单独打包分发。

## 与用户描述的核对

用户介绍为「约 6.1k Star」。实际查询为 **11,914 Star**——项目 2026-10-29 才创建、一个多月涨到近 1.2 万，星数增长很快，6.1k 应是较早时点的数据。其余描述（双击安装、桌面图标、独立窗口、全屏/右键返回/滚轮、环境检测修复、QEMU + android-x86）与仓库文档一致。

## 目录结构（284 文件）

`src/`（94，`main.js` 139 KB + `core/` 等）、`test/`（55，含 20 个 PowerShell 探测脚本）、`docs/`（50，截图与宣传素材）、`.github/`（28）、`build/`（23，打包与安装脚本）、`tools/`（19）、根目录 9 项、`scripts/`（4）、`assets/`（1）、`engine/`（1）。

文件类型：js 122、md 46、png 33、**ps1 23**、json 17、html 9、txt 8、jpg 5、yml 4、css 4、py 2、**apk 1**。

## 审计结论：未发现后门特征

1. **依赖极简**：`package.json` 仅 3 个依赖——`@napi-rs/lzma`（LZMA 压缩）、`electron`、`electron-builder`（后者为开发依赖）。**无 `postinstall` / `preinstall`** 钩子。
2. **无二进制入库**：全树无 `.exe` / `.dll` / `.msi` / `.vbs` / `.scr`。唯一可执行物是 `assets/PinyinIME.apk`（1.6 MB，内置中文输入法），属功能资产。
3. **无遥测**：`src/main.js`（139 KB，主进程）全文只出现 1 个 URL——本项目的 GitHub README 链接。未见上报端点、埋点或统计 SDK。
4. **运行时本地打包，不是运行时下载**：`electron-builder.yml` 的 `extraResources` 从 `build/runtime` 取运行时；`build/prepare-runtime.js`（8.4 KB）全文**无 http 下载、无注册表写入、无提权**关键词。`engine/` 目录只有 `README.md`（引擎本体不入 git）。
5. **安装脚本干净**：`build/installer.nsh`（2.2 KB）无网络请求、无 `reg add`、无提权调用。

## 风险与注意事项（非后门，但要知道）

1. **PowerShell 动态编译 + 绕过执行策略**：`src/core/win/agent.ps1`（66.8 KB）、`windowctl.ps1`（5.4 KB）用 `powershell -NoProfile -ExecutionPolicy Bypass -File` 运行时调用，并用 `Add-Type -TypeDefinition` 动态编译 C#。这是做窗口控制与输入模拟的正常手法，但「Bypass + 动态编译」会让部分杀软告警，也意味着**运行时仓库里的脚本有对本机窗口的操控能力**——这是它的功能，不是隐藏行为。
2. **有 23 个 `.ps1`，其中 20 个在 `test/`**：这些是作者调试用的探测脚本（截图、鼠标、UIA、窗口枚举等），不会随安装包执行，但读代码时容易误判，先看是否在 `test/`。
3. **运行时是 1.37 GB 独立包**：Release 的 `ApkStart-runtime-v0.6.6.zip` 约 1,366.9 MB（含 QEMU + 系统镜像）。**本备份只含 16.3 MB 代码**，不含运行时；离线备份需另存 Release 资产。
4. **一处下载动作**：`src/core/installer.js`（27.5 KB）在兼容性流程中有下载与校验（`installer.compat.downloading`、`playImageInfo().ok`），未见可疑域名；具体端点未逐个核验。
5. **`dist.lnk` 是作者误提交**：1,588 字节的 Windows 快捷方式，内含构建者本机路径（`C:\Users\...`、`shell32.dll,-21813`），无危害但属仓库卫生问题，也是「该仓库不太在意泄路径」的信号。
6. 作者另有 Gitee 镜像（`gitee.com/daily-miku/apkstart`），README 中指向该处下载，取舍自辨。

## 与上游同步

```bash
git remote add upstream https://github.com/RoutineMiku/apkstart.git
git fetch upstream && git merge upstream/main
```
