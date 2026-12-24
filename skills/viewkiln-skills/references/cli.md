# CLI 与工程

先看工程依赖与锁文件。已固定 `@viewkiln/cli` 时优先用工程内的命令，如 `pnpm exec vk` 或已有的 npm 脚本。用同一入口运行 `vk --version`、`vk doctor` 和 `vk --json`，确认 CLI、Web 编译器、预览 Runtime 和资源版本一致。

缺少命令时查阅[安装指南](https://github.com/Ceytrain/ViewKiln/blob/main/docs/start.md#install-the-cli)，确认目标版本已在用户的源发布。包名为 `@viewkiln/cli`，命令为 `vk`。不要用 `npm install vk` 或 `npx vk`，避免强制覆盖同名命令。保留可选依赖，缺少对应平台的原生包时查阅源码构建指南。npm 版自带固件 SDK。源码维护者单独使用 `vk doctor --source`。

## 选择入口

已有工程先读 `viewkiln.json`、`viewkiln.config.json` 和依赖锁。以下各行是独立选项，使用真实路径替换示例。

| 任务 | 执行 |
| --- | --- |
| 列出本版提供的选项 | `vk new --list --json` |
| 从 Vue 脚手架开始 | `vk new panel --template vue --json` |
| 从完整示例开始 | `vk new brew --demo bloom --json`，进入 brew 执行 `npm ci` |
| 同时创建界面与固件 | `vk new coffee --ui vue --firmware cmake --json` |
| 接入已有组件 | `vk init --dir app --entry src/Panel.tsx --json` |
| 在两个已有目录的父目录建立关联 | `vk init --ui app --firmware cmake --firmware-dir board --json` |

交互终端可直接用 `vk`、`vk new` 或 `vk init`。自动化使用显式参数，按退出码处理失败。仅对支持的子命令使用 `--json`。保持原包管理器与构建配置，先看将要写入的路径，避免强制覆盖。

## 构建与交付

1. 在工作区确认 UI、固件目录和可选 target。`viewkiln.json` 中的路径相对工作区，`firmware.header` 是相对固件工程的**目录**。更改目录关联后重开预览。
2. 运行 `vk build --project panel`，按命令实际输出查收 `.vkp`。有离线描述时使用 `vk build --project panel --target path/to/vk.device.json`。配置指向缺失文件时查清路径。
3. 固定应用用 `vk build --project coffee --format c`，在已关联的固件目录核对 `ui_bundle.h`，再用原生工具链重建固件。独立导出用 `vk build --project panel --format c -o ui`。显式输出目录优先。
4. 保留工作区清单、界面配置、依赖锁及固件的 SDK 版本。升级 CLI 后先复查版本和设备能力，现存工程里的 SDK 不会随 CLI 自动升级。
