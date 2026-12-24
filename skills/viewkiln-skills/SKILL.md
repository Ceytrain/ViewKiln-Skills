---
name: viewkiln-skills
description: 在 ViewKiln 工程中使用 vk CLI、创建或接入 Workspace、导出 VKP 或 ui_bundle.h、移植 Runtime SDK 和 Port、开发 Web 界面与设备能力绑定、使用 Studio 和 DevTools、调试实机及优化动效、帧率和内存。遇到 ViewKiln 构建失败、显示异常或触控卡顿时也使用。
---

# ViewKiln Skills

先确认用户想交付什么、手上有什么工程和设备。按当前阻塞点只读下表中最相关的一份。任务跨阶段时，在进入下一阶段前再读对应指南。

| 用户的目标或问题 | 首选指南 | 这一步的完成依据 |
| --- | --- | --- |
| 安装、创建工程、接入已有工程、管理版本、构建或导出 | [CLI 与工程](references/cli.md) | 工程入口、目标及产物路径已核实 |
| 新板、新屏、Runtime SDK、Port、内存和固件能力声明 | [Runtime 接入](references/runtime.md) | 显示、输入、时钟与资源预算有实际依据 |
| 界面设计、Web 语义、组件、动画、交互及设备绑定 | [应用开发](references/application.md) | 视觉和操作结果符合目标，已说明兼容边界 |
| 本地预览、Studio、DevTools、设备连接和问题复现 | [工具与调试](references/tools.md) | 能定位问题发生的入口和阶段 |
| 掉帧、延迟、扫屏、内存超限和动效错峰 | [优化流程](references/performance.md) | 有同条件对比、画质和代价记录 |

## 路由示例

- “从 BLOOM 建工程并上板”先用 CLI 创建并构建。有可接收应用的固件就转工具指南。需要自己点屏才读 Runtime。
- “设备读数没变化”先用工具指南核对声明和回写。缺少固件能力转 Runtime，绑定或视觉状态错误转应用开发。
- “拖动卡顿”先用优化流程选指标，按需查工具。没有测量依据时先复现。

## 共同约束

ViewKiln 致力于还原 Web 技术所表达的视觉效果、布局关系、动画行为与人机交互语义。能在编译期确定的计算和资源尽量提前规划。Runtime 执行应用数据，Host 管理平台调度，Backend 负责绘制，设备通过 Capabilities 提供业务和权限。保留通用接口，避免为单个组件、分辨率或芯片增加分支。

核对实际版本和目标能力。只报告已经验证的层级，明确区分浏览器、Runtime 预览和硬件结果。写设备前确认目标、授权和恢复方式。
