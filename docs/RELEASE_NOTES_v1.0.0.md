# Release Notes — v1.0.0

**ESP32-S3 dev board CO2 sensor with OLED display** · 发布日期：**2026-12-31**

[![Release](https://img.shields.io/badge/tag-v1.0.0-brightgreen)](../../releases/tag/v1.0.0)
[![ESPHome](https://img.shields.io/badge/ESPHome-2026.11.3-blue)](https://esphome.io/)

---

## 变更概览

v1.0.0 是项目的首个正式发布版本，整合 2026-12-27 至 2026-12-31 的全部迭代：

- 在 ESP32-S3-DevKitC-1 上通过 ESPHome 驱动 SCD40 与 SSD1306 128×64 OLED，实时采集并显示 **CO₂ / 温度 / 湿度**。
- 完成 OLED 三行界面定稿、两个音量键交互（开关屏 / 网络信息滚动）、Home Assistant 显示开关实体。
- 新增按 CO₂ 分级的 RGB 状态呼吸灯（50 Hz 余弦呼吸），呼吸周期与亮度范围可在 HA 中实时调整并持久化。

## 新增功能

- **环境采集**：SCD40（`0x62`）`periodic` 模式，10 s 上报；`CO2 浓度`、`Temp 温度`、`Hum 湿度` 三个 HA 实体。
- **OLED 128×64 界面**：
  - 第一行：日期 `yyyy/mm/dd` + 24 小时时间 `hh:mm:ss` + 4 级 Wi-Fi 信号竖条；
  - 第二行：居中 `CO2 xxxppm`（18 px 粗体）；
  - 第三行：中文标签「温度」「湿度」+ 15 px 大号数值（极端宽度自动降级 13 px）。
- **按键**：音量+（`GPIO40`）开关屏；音量-（`GPIO39`）切换第一行网络信息 `SSID / IP / RSSI`，超宽自动横向滚动。
- **HA 实体**：`OLED 显示开关`（switch）、`LED Breath Period 呼吸周期`、`LED Breath Min 最低亮度`、`LED Breath Max 最高亮度`（number，写入 Flash 持久化）。
- **RGB 状态灯**：WS2812（`GPIO48`）按 CO₂ `<1000` 绿、`1000–1500` 橙、`>1500` 红；余弦呼吸默认周期 4000 ms、亮度 5%–100%、50 Hz 更新；与 OLED 开关同步亮灭。

## 修复问题

- 字体中文字形重复导致的 `duplicate glyph` 校验错误（`温度湿` 去重）。
- 日期字段误用 `day`（应为 `ESPTime::day_of_month`）。
- `altitude_compensation` 缺少单位（修正为 `622m`）。
- HA `number` 实体纯中文命名归一化冲突（增加 `Period` / `Min` / `Max` ASCII 片段）。
- 颜色更新重置呼吸亮度导致呼吸相位被打断（颜色动作不再写 `brightness`）。
- 长文本/极端宽度溢出：温湿度行自动降级字号，网络信息自动滚动，时间与信号竖条固定分槽。

## 移除内容

- 未使用的 `arial-narrow-bold.ttf`。
- 默认界面的 SSID 标题栏、IP 与 dBm 文本行（改由音量- 查看）。
- 音量- 的 10 秒临时 IP 显示逻辑。

## 硬件相关内容

| 器件 | 连接 |
|---|---|
| ESP32-S3-DevKitC-1 N16R8 | USB-Serial/JTAG 日志与烧录 |
| SCD40 | `VDD→3V3`、`GND→GND`、`SDA→GPIO41`、`SCL→GPIO42`，地址 `0x62` |
| SSD1306 128×64 | `VCC→3V3`、`GND→GND`、`SDA→GPIO41`、`SCL→GPIO42`，地址 `0x3C` |
| WS2812 RGB | 板载，`GPIO48`（GRB，1 颗） |
| 音量+ / 音量- | `GPIO40` / `GPIO39`，按下接地 |

🔴 SCD40 必须 3.3 V 供电，就近 10 µF + 100 nF 退耦；峰值约 205 mA。

## 软件相关内容

| 项目 | 值 |
|---|---|
| ESPHome | 2026.11.3 |
| 框架 | ESP-IDF 5.5.x |
| 板型 | `esp32-s3-devkitc-1`，16 MB Flash |
| 构建产物 | `scd40-oled.bin = 0xe1b60`（约 924 KB），app 分区余 89% |
| 资源占用 | RAM 31.6%，Flash 11.4% |
| 验证 | `esphome config` 通过；`esphome compile` 成功，无新增告警 |

### 文件校验（SHA-256）

| 文件 | SHA-256 |
|---|---|
| `scd40-oled.yaml` | `8146f821b0bd29bfaed3a0e5a7164e05aaca1c2ed8b45edbced0919b9e6b95b0` |
| `secrets.yaml.example` | `105dce1d1d3e8cebe4c61d1e9829e1751a6cd86aac320bd3d72a146b5384161f` |
| `fonts/arial-bold.ttf` | `d72db21f9242aedd6b917d8549ad5921766b24d5f8d0becfda2ff4c620b3c2e0` |
| `fonts/arial-unicode.ttf` | `876af2cd4854644e7f3e7feb2f688997fdb3343c6df6693611209c9dfb47ccec` |

## 已知限制

1. 最新配置已通过校验与编译，**尚未在硬件上完成烧录验证**；烧录前请确认 I²C 扫描日志同时出现 `0x3C` 与 `0x62`。
2. SCD40 地址固定 `0x62`，单总线仅支持一颗；仅支持 3.3 V 供电。
3. OLED 200 ms 全屏刷新在 100 kHz I²C 下约阻塞主循环 90 ms，50 Hz 呼吸可能偶发跳步（最大约量程 7%）；可把 I²C 提至 400 kHz 或增大 `display_update_interval`。
4. HA 运行时调整的呼吸参数以 Flash 保存值为准，`substitutions` 仅作首次默认值。
5. 仓库内字体为 macOS 系统 Arial，仅供本地构建；公开分发请替换开源字体。
6. 本仓库不含 `secrets.yaml`，Wi-Fi 与 API/OTA/AP 密钥需自行生成。

## 提交与版本信息

| 项目 | 值 |
|---|---|
| 版本 | `v1.0.0` |
| 标签 | [`v1.0.0`](../../releases/tag/v1.0.0) |
| 提交 | [`810845b`](https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display/commit/810845b) |
| 分支 | `main` |
| 发布日期 | 2026-12-31 |
| 仓库 | [Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display](https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display) |
| 完整日志 | [CHANGELOG.md](../CHANGELOG.md) |
| 使用说明 | [README.md](../README.md) |

### 校验与升级

```bash
# 校验配置
uvx esphome@2026.11.3 config scd40-oled.yaml

# 串口烧录 / OTA 升级
uvx esphome@2026.11.3 run scd40-oled.yaml --device /dev/cu.usbmodem21101
```

---

**完整变更历史与逐条说明请见 [CHANGELOG.md](../CHANGELOG.md)。**
