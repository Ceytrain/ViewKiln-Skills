# ViewKiln Skills

一个按任务加载的开发指引，适用于 ViewKiln 0.4.4。仅需将 [viewkiln-skills](skills/viewkiln-skills) 整个目录放入支持 SKILL.md 的工具的技能目录，保留子目录结构。已安装旧版时移出旧入口，避免重复触发。无需安装 SDK 即可查阅指引。

在支持显式调用的工具中，可以直接输入 `$viewkiln-skills 用现有工程预览界面，先不要连接设备`。也可以从 [路由表](skills/viewkiln-skills/SKILL.md) 按需阅读。

| 指南 | 例子 |
| --- | --- |
| [CLI 与工程](skills/viewkiln-skills/references/cli.md) | 从 Vue 工程导出固件可用的头文件 |
| [Runtime 接入](skills/viewkiln-skills/references/runtime.md) | 在没有整屏缓冲的板子上接入屏幕和触摸 |
| [应用开发](skills/viewkiln-skills/references/application.md) | 为设备命令设计待确认和拒绝状态 |
| [工具与调试](skills/viewkiln-skills/references/tools.md) | 从离线预览切换到目标设备 |
| [优化流程](skills/viewkiln-skills/references/performance.md) | 解释平均帧率正常时的按键卡顿 |

[MIT License](LICENSE)
