# PlantCare ESP32

PlantCare 是一台单盆植物照护装置。ESP32 根据土壤湿度判断是否需要浇水，用灯色和屏幕表情显示状态，人体感应器检测到有人靠近时才触发日常语音提醒。按下浇水确认键后，设备等待水分渗透，再用连续读数确认是否恢复。

照护判断在设备上完成。启用 Gemini 后，固件会核对生成说明中的数值，再将说明写入本地日志。网络或校验失败时使用本地模板。

## 运行固件

安装 PlatformIO 后，在仓库根目录编译整机固件：

```sh
pio run --project-dir PlantCare_R7_2 -e app
```

接线、烧录、串口设置和无 TF 卡版本请见[固件指南](PlantCare_R7_2/README.md)。

## 实机验证

一次 17.17 小时的实机运行记录了 207 条有效样本，前 12 小时为 144/144 条，期间无重启。[查看实机记录摘要](PlantCare_R7_2/report_12h/summary.md)

- [整机主程序](PlantCare_R7_2/src/app/main.cpp)
- [照护状态判断](PlantCare_R7_2/lib/PC_Care/CareState.cpp)
- [模块测试程序](PlantCare_R7_2/src/tests)
