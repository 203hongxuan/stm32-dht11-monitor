# dh11-sensor-monitor
dh11-sensor-monitor

# STM32 DHT11 温湿度监测

## 当前进度
- 已搭建 STM32CubeMX + Keil MDK 工程，使用 HAL 库
- 已通过 AC6 编译，0 errors
- 下一步：串口重定向 `printf`，读取 DHT11 并打印温湿度

## 硬件
- STM32F103C8T6 最小系统板
- DHT11 温湿度模块
- ST-Link V2
- CH340 USB 转 TTL 串口模块
