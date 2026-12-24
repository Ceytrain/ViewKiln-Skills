# Runtime 接入

先确认板上是否已安装可接收应用的 Runtime。仅更新受支持的应用时，核对设备描述和接收模式后使用开发工具即可。新移植先记录可用 RAM、Flash、栈、分辨率、像素格式、屏幕接口和输入方向。

## 选择最短的硬件路径

- **通用 C99**　从完整源码根目录执行 `cmake -S ports/generic/example -B build/panel` 和 `cmake --build build/panel --config Release`。运行 panel，核对首帧和点击后的两次 RGB565 校验值。将同样的调用顺序接入板级工程。
- **已有 CMake**　使用与固件配套的 SDK，将 `VK_FIXED_IDS` 设为导出头的绝对路径，再 `add_subdirectory(viewkiln/runtime)` 并链接 `viewkiln_generic`。路径按 SDK 安装目录调整。
- **ESP-IDF**　参考 `ports/esp32/minimal`。在 IDF 的 project.cmake 前包含 `viewkiln/ports/esp32/viewkiln.cmake`。最小示例使用内存输出，实际点屏需要接入 BSP。
- **NuttX**　先验证系统的 LCD 或 framebuffer。`vk init --firmware nuttx --dir apps` 可接入应用目录。启用 `CONFIG_GRAPHICS_VK_RUNTIME=y`，传入绝对路径 `VK_ROOT` 和 `VK_FIXED_IDS`。用 NSH 的 `vk_runtime` 验证首帧，`vk_runtime 20 20` 注入点击。持续交互需要接入真实事件循环。

## 固定应用的最小移植

1. 通过导出命令整体替换 `ui_bundle.h`，仅一个编译单元定义 `VK_UI_BUNDLE_IMPLEMENTATION`。保持板级设置和业务代码独立。
2. 实现 `vk_board_present(pixels, width, y, rows)`，核对 RGB565、行号、方向和字节序。同步接口返回前写完，或复制到驱动持有的缓冲。不能在 Runtime 复用行缓冲时继续让 DMA 读取它。实现 `vk_board_signal(id, value)` 处理应用信号。
3. 检查 `vk_board_ui_init()` 的结果。将坐标转换到逻辑屏幕，给 `vk_board_ui_touch(down, x, y, now_ms)` 发送按下、移动和松手。用同一单调毫秒时钟推进 `vk_board_ui_tick(now_ms)`，检查错误。退出时调用 `vk_board_ui_close()`。
4. 实测色条、四角触控、首帧、连续交互和空闲。保留面板观测，内存输出的校验值无法证明屏幕时序正确。

## 资源和设备能力

- 核对生成头中的工作区、图层与裁剪计划，另计行缓冲、帧缓冲、栈、DMA 对齐和驱动占用。RGB565 单帧净载荷为宽 × 高 × 2 字节。无整帧内存时先评估行块输出。`UI_HOST_BACKDROP` 要求可读背景，查通用 Port 的整帧需求，资源不足时报告缺口。
- 可替换应用按设备预算检查候选包、启动和失败恢复。不要把固定包的容量当成所有包的预算。Host 负责缓冲所有权和存储策略。只有真实提供换页确认的驱动才能据此复用前台页。
- 用 `vk_device_module_t` 描述业务能力，汇入 `vk_device_catalog_t`。复用 SDK 的描述导出或连接设备查询，生成 `vk.device.json`，验证正常与拒绝的命令。保持开发接收通道可选，固件独立控制权限和量产升级。
