# ESP32-S3 dev board CO2 sensor with OLED display

> 基于 **ESP32-S3-DevKitC-1（N16R8）** + **Sensirion SCD40** + **SSD1306 128×64 OLED** 的 ESPHome 环境监测终端：实时采集并显示 CO₂ 浓度、温度、相对湿度，同时提供 Home Assistant 实体、实体按键控制与板载 RGB 状态呼吸灯。

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.11.3-blue)](https://esphome.io/)
[![ESP-IDF](https://img.shields.io/badge/ESP-IDF-5.5.x-green)](https://docs.espressif.com/projects/esp-idf/)
[![Board](https://img.shields.io/badge/ESP32--S3-DevKitC--1%20N16R8-orange)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html)
[![Release](https://img.shields.io/badge/release-v1.0.0-brightgreen)](../../releases/tag/v1.0.0)

---

## 目录

- [功能概览](#功能概览)
- [硬件要求与接线](#硬件要求与接线)
- [快速开始](#快速开始)
- [OLED 显示界面](#oled-显示界面)
- [按键逻辑](#按键逻辑)
- [RGB 状态呼吸灯](#rgb-状态呼吸灯)
- [Home Assistant 实体](#home-assistant-实体)
- [可调参数](#可调参数)
- [目录结构](#目录结构)
- [版本与变更记录](#版本与变更记录)
- [已知限制](#已知限制)
- [字体与许可说明](#字体与许可说明)

---

## 功能概览

| 模块 | 说明 |
|---|---|
| 环境采集 | SCD40 每 5 s 完成一次内部测量，ESPHome 每 10 s 上报 CO₂（ppm）、温度（°C）、湿度（%RH） |
| OLED 显示 | SSD1306 128×64，三行布局：日期/时间/Wi-Fi 信号竖条、CO₂ 大字、温度 + 湿度 |
| 网络信息 | 按音量- 后第一行切换为 `SSID / IP / RSSI`，超宽自动横向滚动，再按恢复 |
| 按键控制 | 音量+ 开/关屏幕；音量- 切换第一行网络信息 |
| RGB 状态灯 | 板载 WS2812 按 CO₂ 浓度显示绿/橙/红，亮度按余弦曲线呼吸，与 OLED 开关同步 |
| Home Assistant | 传感器、Wi-Fi 信息、按键、OLED 显示开关、RGB 呼吸参数（周期/最低/最高亮度）均为 HA 实体 |

---

## 硬件要求与接线

| 器件 | 型号 / 规格 | 接口与引脚 | 备注 |
|---|---|---|---|
| 主控 | ESP32-S3-DevKitC-1，N16R8（16 MB Flash / 8 MB PSRAM） | USB-Serial/JTAG（`/dev/cu.usbmodem*`） | `logger.hardware_uart: USB_SERIAL_JTAG` |
| CO₂ 传感器 | Sensirion SCD40 | I²C 固定地址 `0x62` | **3.3 V 供电**，峰值约 205 mA，就近加 10 µF + 100 nF 退耦 |
| OLED | SSD1306 128×64（0.96"） | I²C 地址 `0x3C` | 与 SCD40 共用总线 |
| RGB 状态灯 | 板载 WS2812（1 颗，GRB） | `GPIO48` | 可通过 `substitutions.rgb_led_pin` 修改 |
| 音量+ 按键 | 轻触开关，低电平有效 | `GPIO40` | 内部上拉 + 20 ms 消抖 |
| 音量- 按键 | 轻触开关，低电平有效 | `GPIO39` | 内部上拉 + 20 ms 消抖 |

### 接线表（你好小智 V1.0 PCB）

| 器件引脚 | 接到 ESP32-S3 | 说明 |
|---|---|---|
| SCD40 `VDD` | `3V3` | 🔴 不要接 5 V：V_IH = 0.65×V_DD，5 V 供电时 3.3 V 逻辑高电平余量不足 |
| SCD40 `GND` | `GND` | 与主控共地，线尽量短 |
| SCD40 `SDA` | `GPIO41` | 与 OLED 的 SDA 共线 |
| SCD40 `SCL` | `GPIO42` | 与 OLED 的 SCL 共线 |
| OLED `VCC / GND / SDA / SCL` | `3V3 / GND / GPIO41 / GPIO42` | 地址 `0x3C` |
| 音量+ / 音量- | `GPIO40` / `GPIO39` | 按下接地 |

- I²C 总线频率 100 kHz，启动时执行扫描，日志应同时出现 `0x3C` 与 `0x62`。
- 模块自带 10 kΩ 上拉；若使用裸片或自绘板，SDA/SCL 各加 4.7–10 kΩ 上拉到 3.3 V。
- 不要撕除或遮挡 SCD40 顶部白色滤膜。

---

## 快速开始

### 1. 准备密钥文件

```bash
cp secrets.yaml.example secrets.yaml
```

编辑 `secrets.yaml`，至少替换：

```yaml
wifi_ssid: "你的 2.4GHz Wi-Fi 名称"      # ESP32-S3 不支持 5GHz
wifi_password: "你的 Wi-Fi 密码"
```

`api_encryption_key`、`ota_password`、`ap_password` 需替换为自行生成的值（例如 `openssl rand -base64 32`）。`secrets.yaml` 已被 `.gitignore` 忽略，**切勿提交**。

### 2. 校验与编译

```bash
uvx esphome@2026.11.3 config scd40-oled.yaml
uvx esphome@2026.11.3 compile scd40-oled.yaml
```

离线环境可加 `--offline` 并把构建目录指向临时目录：

```bash
ESPHOME_DATA_DIR=/tmp/esphome-scd40-oled-data uvx --offline esphome@2026.11.3 compile scd40-oled.yaml
```

### 3. 烧录

```bash
uvx esphome@2026.11.3 run scd40-oled.yaml --device /dev/cu.usbmodem21101
```

首次通过 USB 串口烧录；之后可 OTA 升级。烧录后设备会以 `scd40-oled` 名称接入 Wi-Fi，并在 Home Assistant 的 ESPHome 集成中自动发现。

---

## OLED 显示界面

### 默认界面（SSD1306 128×64，三行）

```text
┌────────────────────────────┐
│2026/12/30 23:58:57  ▂▄▆█  │ ← 左：日期 yyyy/mm/dd；右：时间 hh:mm:ss + 4 级信号竖条
│        CO2 586ppm         │ ← 居中 18px 粗体
│ 温度 24.6°C    湿度 45%   │ ← 10px 中文标签 + 15px 大号数值
└────────────────────────────┘
```

| 元素 | 规格 |
|---|---|
| 日期 / 时间 | 11 px Arial Bold；日期左对齐 x=1，时间右边界固定 x=108；时间源为 SNTP（Asia/Shanghai） |
| Wi-Fi 竖条 | 固定 15 px 槽位（x=112–126），3 px 宽、1 px 间距，高度 3/6/9/11 px，底边 y=13 |
| CO₂ | 18 px Arial Bold，顶部居中 y=18；无数据时显示 `CO2 --ppm` |
| 温度 / 湿度 | 标签 10 px Arial Unicode（`温度`/`湿度`），数值 15 px Arial Bold（`°C`/`%`）；极端宽度自动降级到 13 px |

信号竖条根数映射：RSSI ≥ -55 dBm → 4 根；≥ -67 → 3 根；≥ -78 → 2 根；更弱 → 1 根；未连接 → 0 根。

### 网络信息界面（按音量- 切换）

```text
┌────────────────────────────┐
│SSID: TP-LINK_louie  IP: 19 …│ ← 12 px，超宽时 20 px/s 横向滚动（尾部留白 24 px 循环）
│        CO2 586ppm         │
│ 温度 24.6°C    湿度 45%   │
└────────────────────────────┘
```

- 文本格式：`SSID: <ssid>  IP: <ip>  <rssi>dBm`；不足 126 px 时静态左对齐，超出时滚动。
- 显示刷新周期 200 ms（滚动约 4 px/帧）；SCD40 上报周期独立为 10 s。

---

## 按键逻辑

| 按键 | 引脚 | 功能 |
|---|---|---|
| 音量+ | `GPIO40` | **OLED 显示开关**：按一下关屏（SSD1306 `0xAE`），再按一下亮屏（`0xAF` 并立即重绘）；同时联动 RGB 状态灯亮灭 |
| 音量- | `GPIO39` | **第一行切换**：在「日期/时间/竖条」与「SSID / IP / dBm」之间切换 |

- 两键均配置内部上拉、低电平有效、20 ms 消抖。
- 关屏后显示回调直接返回，SCD40 采集、HA 上报、RGB 呼吸逻辑不受影响；关屏期间按音量- 仅切换状态，不会唤醒屏幕。
- 物理按键与 HA 的 `OLED 显示开关` 共用 `globals.display_on`，状态双向同步。

---

## RGB 状态呼吸灯

### 颜色分级（按四舍五入后的整数 ppm 判定）

| CO₂ 浓度 | 颜色 | RGB 值 |
|---|---|---|
| < 1000 ppm | 绿色 | `0x00FF00` |
| 1000 – 1500 ppm（含边界） | 橙色 | `0xFFA500` |
| > 1500 ppm | 红色 | `0xFF0000` |

### 呼吸亮度

```text
brightness = min + (max − min) × (0.5 − 0.5 × cos(2π × (millis() % T) / T))
```

- 默认：周期 `T = 4000 ms`（渐亮 2 s + 渐暗 2 s），最低亮度 `5%`，最高亮度 `100%`，颜色通道保持不变。
- 更新频率 **50 Hz**（`led_breath_update_interval: 20ms`），默认周期下每周期 200 个亮度台阶。
- 亮度由 `millis()` 绝对时间计算，调度延迟不会累积相位误差；颜色切换时保持当前呼吸相位。
- **同步规则**：`display_on = true` 且 CO₂ 读数有效时按上表点亮并呼吸；`display_on = false`、无有效读数或读数为 NaN 时熄灭。
- 状态灯 `status_led` 设为 `internal: true`，不单独暴露为 HA light 实体，仅由 `update_rgb_led` 脚本与呼吸 `interval` 控制。

---

## Home Assistant 实体

刷入后自动挂载到设备 **SCD40 环境监测**（ESPHome 集成），无需重新配对。

| 平台 | 名称 | 内部 ID | 说明 |
|---|---|---|---|
| `sensor` | CO2 浓度 | `co2_ppm` | ppm，0 位小数，`carbon_dioxide` / `measurement` |
| `sensor` | Temp 温度 | `temp_c` | °C，1 位小数，`temperature` / `measurement` |
| `sensor` | Hum 湿度 | `humidity_rh` | %RH，1 位小数，`humidity` / `measurement` |
| `sensor` | WiFi 信号强度 | `wifi_rssi` | dBm，60 s 更新 |
| `text_sensor` | WiFi SSID | `wifi_ssid` | 第一行网络信息用 |
| `text_sensor` | WiFi IP | `wifi_ip` | 第一行网络信息用 |
| `binary_sensor` | VolUp Display Switch | `key_volume_up` | 音量+ 按下状态 |
| `binary_sensor` | VolDown Net Info | `key_volume_down` | 音量- 按下状态 |
| `switch` | OLED 显示开关 | `oled_display_switch` | ON = 亮屏，OFF = 关屏；与音量+ 同步；默认 ON |
| `number` | LED Breath Period 呼吸周期 | `led_breath_period` | 500–20000 ms，步进 100，默认 4000 |
| `number` | LED Breath Min 最低亮度 | `led_breath_min` | 1–100 %，步进 1，默认 5 |
| `number` | LED Breath Max 最高亮度 | `led_breath_max` | 1–100 %，步进 1，默认 100 |

> `entity_id` 由 HA 按名称自动生成（如 `switch.scd40_oled_...`、`number.scd40_oled_...`），以设备实体页实际显示为准，可手动改短。
>
> 🔴 实体名称必须包含可区分的 ASCII 片段（如 `Period` / `Min` / `Max`），纯中文或仅中文区分的名称在 ESPHome 归一化后会冲突。

---

## 可调参数

### `substitutions:`（编译期默认值）

| 变量 | 默认值 | 说明 |
|---|---|---|
| `device_name` | `scd40-oled` | 设备名 / fallback 热点前缀 |
| `friendly_name` | `SCD40 环境监测` | HA 中显示名称 |
| `i2c_sda` / `i2c_scl` | `GPIO41` / `GPIO42` | I²C 引脚 |
| `scd4x_address` / `oled_address` | `0x62` / `0x3C` | I²C 地址 |
| `rgb_led_pin` | `GPIO48` | 板载 WS2812 数据脚 |
| `led_breath_period_ms` | `4000` | 呼吸周期默认值（ms） |
| `led_breath_min_percent` | `5` | 最低亮度默认值（%） |
| `led_breath_max_percent` | `100` | 最高亮度默认值（%） |
| `led_breath_update_interval` | `20ms` | 呼吸亮度刷新周期（50 Hz） |
| `key_volume_up_pin` / `key_volume_down_pin` | `GPIO40` / `GPIO39` | 按键引脚 |
| `scd4x_update_interval` | `10s` | 传感器上报周期 |
| `display_update_interval` | `200ms` | OLED 刷新周期（用于网络信息滚动） |

### 运行时调整（HA）

- `LED Breath Period 呼吸周期`：500–20000 ms，调整后即时生效，值写入 Flash 持久化（`restore_value: true`），重启后保持。
- `LED Breath Min 最低亮度`：1–100%；最低不低于 1%，避免 0% 被 `light` 判为关灯。
- `LED Breath Max 最高亮度`：1–100%；`max < min` 时自动按 `min` 处理。

### 传感器配置

| 项目 | 值 | 说明 |
|---|---|---|
| `measurement_mode` | `periodic` | SCD40 内部每 5 s 测量一次 |
| `temperature_offset` | `4.0` | 自热补偿（从读数扣除），可按参考温度计实测修正 |
| `altitude_compensation` | `622m` | 海拔补偿（米），0 m 为标准大气压 1013 mbar |
| `automatic_self_calibration` | `true` | 需每周接触新鲜空气；长期密闭可改 `false` 后做强制校准 |

---

## 目录结构

```text
ESP32-S3 dev board CO2 sensor with OLED display/
├── README.md                     # 项目说明（本文件）
├── CHANGELOG.md                  # 变更日志（Keep a Changelog / SemVer）
├── docs/
│   └── RELEASE_NOTES_v1.0.0.md   # v1.0.0 发布说明
├── scd40-oled.yaml               # ESPHome 主配置
├── secrets.yaml.example          # 密钥模板（复制为 secrets.yaml 后填写）
├── .gitignore
└── fonts/
    ├── arial-bold.ttf            # 日期/时间、CO₂、温湿度数值
    └── arial-unicode.ttf         # 中文标签「温度」「湿度」
```

---

## 版本与变更记录

| 项目 | 值 |
|---|---|
| 当前版本 | **v1.0.0**（2026-12-31） |
| 版本标签 | [`v1.0.0`](../../releases/tag/v1.0.0) |
| 完整变更日志 | [`CHANGELOG.md`](CHANGELOG.md) |
| 发布说明 | [`docs/RELEASE_NOTES_v1.0.0.md`](docs/RELEASE_NOTES_v1.0.0.md) |
| 构建环境 | ESPHome 2026.11.3 / ESP-IDF 5.5.x / `esp32-s3-devkitc-1` |
| 固件大小 | `scd40-oled.bin = 0xe1b60`（约 924 KB），app 分区余 89%，RAM 31.6%，Flash 11.4% |

---

## 已知限制

1. **实机状态**：`v1.0.0` 已通过 `esphome config` 校验与完整编译，但截至本版本尚未在硬件上完成端到端验证；此前在你好小智板上曾出现 SCD40（`0x62`）无应答，烧录前请先确认 I²C 扫描日志中同时出现 `0x3C` 与 `0x62`。
2. **SCD40 地址固定**：`0x62` 不可改，同一条 I²C 总线只能挂一颗 SCD4x；多颗需分总线或加 TCA9548A。
3. **SCD40 供电**：必须 3.3 V 供电；峰值约 205 mA，与 Wi-Fi 发射叠加时需要就近 10 µF + 100 nF 退耦，避免读数跳变或重启。
4. **OLED 刷新阻塞**：200 ms 全屏刷新在 100 kHz I²C 下约阻塞主循环 90 ms，50 Hz 呼吸可能出现偶发跳步（最大约量程 7%）。如需更顺滑，可将 `i2c.frequency` 提高到 `400kHz` 或增大 `display_update_interval`。
5. **中文实体命名**：ESPHome 会把纯中文名归一化为下划线，同平台多实体必须带可区分 ASCII 片段，否则配置校验失败。
6. **SCD40 校准**：ASC 依赖每周接触约 400 ppm 的新鲜空气；密闭房间建议关闭 ASC 并定期做强制校准。新焊接/回流焊后 5 天内不宜做强制校准。
7. **字体授权**：`fonts/` 中为 macOS 自带 Arial 字体，仅供本地构建使用；公开分发或商用请替换为开源字体（如 Noto Sans / DejaVu Sans）并同步调整 `glyphs`。

---

## 字体与许可说明

- 本仓库未附带 `secrets.yaml`，所有凭据需自行生成并妥善保管。
- `fonts/arial-bold.ttf`、`fonts/arial-unicode.ttf` 取自 macOS 系统字体，字形版权归原权利人所有；仓库仅因 ESPHome 编译需要引用，若需再分发请自行替换为开源字体。
