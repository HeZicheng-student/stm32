# STM32 标准外设库工程模板

基于 STM32F103C8T6 的标准外设库（SPL）工程模板，使用 CMake + STM32CubeMX 组织，可在 CLion 中开发、编译与调试。

## 芯片

- STM32F103C8T6（LQFP48，64 KB Flash / 20 KB RAM）

## 目录结构

- `Hardware/`：外设驱动（Key、LED、OLED、PWM）
- `Library/`：STM32F10x 标准外设库
- `Start/`：启动文件与 CMSIS
- `System/`：延时等系统工具
- `User/`：main 与中断服务程序
- `cmake/`：交叉编译工具链配置

## 开发环境

- 工具链：arm-none-eabi-gcc
- 构建：CMake + CMakePresets
- 调试：OpenOCD + ST-Link（`stm32f1_stlink.cfg`）

## 使用

1. 用 CLion 打开本项目
2. 配置 arm-none-eabi 工具链与 CMake Presets
3. 编译后通过 ST-Link 烧录
