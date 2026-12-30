# Changelog

本项目的所有重要变更均记录在此文件中。

格式遵循 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本 2.0.0](https://semver.org/lang/zh-CN/)。

## [Unreleased]

暂无。

## [1.0.0] - 2026-12-31

> 首次发布：ESP32-S3 + SCD40 + SSD1306 128×64 完整环境监测终端固件配置。

### 变更概览

- 基于 ESPHome 2026.11.3 建立独立工程 `scd40-oled.yaml`，实现 CO₂ / 温度 / 湿度采集与 0.96" OLED 显示。
- OLED 由最初的 128×32 两行布局迭代为 **128×64 三行布局**：日期 `yyyy/mm/dd` + 24 小时时钟 + 4 级 Wi-Fi 信号竖条、居中大字 CO₂、中文标签温湿度。
- 两个板载音量键改造为交互键：音量+ 控制屏幕开/关，音量- 在第一行显示并滚动 `SSID / IP / RSSI`。
- 新增 Home Assistant `OLED 显示开关` 实体，与物理音量+ 共用同一状态源并双向同步。
- 新增板载 WS2812 RGB 状态灯：按 CO₂ 浓度绿/橙/红分级、余弦呼吸亮度（50 Hz 刷新），并与 OLED 开关同步亮灭。
- 新增 3 个 HA 可调 `number` 实体（呼吸周期、最低亮度、最高亮度），调整值写入 Flash 持久化。

### 新增功能（Added）

- **环境采集**：SCD40（`0x62`）`periodic` 模式、10 s 上报周期、温度偏移 `4.0`、海拔补偿 `622m`、自动自校准 ASC；输出 `CO2 浓度`、`Temp 温度`、`Hum 湿度` 三个传感器实体。
- **时间同步**：SNTP（`Asia/Shanghai`），服务器 `ntp.aliyun.com`、`time.apple.com`，提供 24 小时时钟与日期。
- **OLED 128×64 界面**：
  - 日期 `yyyy/mm/dd`（11 px，左对齐）+ 时间 `hh:mm:ss`（右边界 x=108）+ 4 级 Wi-Fi 信号竖条（固定 15 px 槽位，3 px 宽、1 px 间距，高度 3/6/9/11 px）。
  - `CO2 xxxppm` 居中 18 px 粗体；`温度`/`湿度` 中文标签 10 px + 数值 15 px 粗体（极端宽度自动降级 13 px）。
  - 无数据占位显示：`----/--/--`、`--:--:--`、`CO2 --ppm`、`--.-°C`、`--%`。
  - 按音量- 切换网络信息行：`SSID: … IP: … -xxdBm`，12 px，全 ASCII 字形；超过 126 px 时以 20 px/s 横向滚动，尾部留白 24 px 循环。
- **按键交互**：
  - 音量+（`GPIO40`）→ `toggle_display`：SSD1306 `0xAF`/`0xAE` 硬件开/关屏，开屏立即重绘。
  - 音量-（`GPIO39`）→ 切换 `show_net_info` 状态并立即刷新第一行。
  - 均启用内部上拉、低电平有效、20 ms 消抖。
- **Home Assistant 实体**：
  - `switch.oled_display_switch`「OLED 显示开关」：`platform: template`，`restore_mode: DISABLED`，默认 ON；开/关动作同时驱动 OLED 与 RGB 状态灯。
  - `number.led_breath_period`「LED Breath Period 呼吸周期」：500–20000 ms，步进 100，默认 4000，`restore_value: true`。
  - `number.led_breath_min`「LED Breath Min 最低亮度」：1–100%，步进 1，默认 5。
  - `number.led_breath_max`「LED Breath Max 最高亮度」：1–100%，步进 1，默认 100。
  - `text_sensor`：`WiFi SSID`、`WiFi IP`；`sensor`：`WiFi 信号强度`（60 s）。
- **RGB 状态灯**：
  - 板载 WS2812（`GPIO48`，GRB，1 颗，`internal: true`），`default_transition_length: 0s`。
  - `update_rgb_led` 脚本按整数 ppm 分级：`< 1000` 绿色 `0x00FF00`、`1000–1500`（含边界）橙色 `0xFFA500`、`> 1500` 红色 `0xFF0000`；OLED 关屏或无有效读数时熄灭。
  - 余弦呼吸：`brightness = min + (max − min) × (0.5 − 0.5·cos(2π·t/T))`，亮度范围与颜色通道独立；**50 Hz** 亮度更新（`led_breath_update_interval: 20ms`）。
  - 呼吸参数在 HA 中实时可调，未就绪时回退 `substitutions` 默认值；内置钳位（周期 ≥ 200 ms、最低亮度 ≥ 1%、最高亮度 ≥ 最低亮度）。

### 变更（Changed）

- **显示驱动**：SSD1306 由 128×32 升级为 **128×64**；`rotation` 按实际安装调整为 `0°`。
- **界面迭代**：
  - 初版两行（`CO2 586 ppm` / `T 24.6℃`）→ 时间 + CO₂ / 温湿度两行 → 128×64 四行 → 最终三行（日期/时间/竖条、CO₂、温湿度）。
  - 温湿度名称由 `T:` / `H:` 改为中文 `温度` / `湿度`，数值由 12 px 放大到 15 px。
  - 信号强度由数字 `-xxdBm` 改为 4 级竖条，并移至第一行时间末尾。
  - 日期格式由 `yyyy:mm:dd` 改为 `yyyy/mm/dd`。
- **按键职责**：音量- 由「临时显示 IP 10 秒」改为「切换第一行网络信息（滚动）」，移除 `ip_show_until` / `ip_show_duration_ms`，恢复 `wifi_ssid` 文本传感器。
- **刷新节拍**：显示刷新周期 5 s → 1 s → 200 ms；呼吸亮度更新频率 20 fps（50 ms）→ **50 Hz（20 ms）**。
- **RGB 控制**：`update_rgb_led` 的颜色动作移除固定 `brightness: 100%`，仅更新颜色，避免每 10 s 重置呼吸相位；亮度统一由 50 Hz `interval` 接管。

### 修复问题（Fixed）

- 修正 ESPHome 字体中文字形重复导致的 `duplicate glyph` 报错：`glyphs` 去重为 `温度湿`。
- 修正日期读取字段错误：`ESPTime` 使用 `day_of_month` 而非 `day`。
- 修正 `altitude_compensation` 单位写法，改为带单位 `622m`（原无单位写法校验不通过）。
- 修正 `number` 实体命名冲突：`最低亮度` 与 `最高亮度` 归一化后同为 `LED ____`，改为包含可区分 ASCII 片段 `Min` / `Max`。
- 修正呼吸亮度被颜色更新打断的问题：颜色切换不再覆盖 `brightness`。
- 修正长文本 / 极端宽度溢出：
  - 温湿度行宽超过 125 px 时自动降级到 13 px 字体；
  - 网络信息超过 126 px 时自动横向滚动，不足则静态显示；
  - 日期 + 时间与信号竖条分槽排布，时间位置不随信号格数变化。
- 修正深色/浅色无关的显示一致性：每帧先 `it.fill(COLOR_OFF)` 清屏再重绘，避免残影。

### 移除（Removed）

- 移除首版中未使用的 `fonts/arial-narrow-bold.ttf`。
- 移除默认界面的 `WiFi: <SSID>` 反白标题栏、`IP x.x.x.x` 与 `-xxdBm` 文本行（改由音量- 第一行查看）。
- 移除音量- 的 10 秒临时 IP 逻辑（`ip_show_until`、`ip_show_duration_ms`）。

### 硬件相关（Hardware）

| 项目 | 内容 |
|---|---|
| 开发板 | ESP32-S3-DevKitC-1，N16R8（16 MB Flash / 8 MB PSRAM） |
| 扩展底板 | 你好小智 V1.0 PCB（OLED 与 SCD40 共用 I²C 总线） |
| I²C 总线 | `SDA = GPIO41`、`SCL = GPIO42`，100 kHz，启动扫描 |
| SCD40 | 地址 `0x62`，**3.3 V 供电**，峰值约 205 mA，建议就近 10 µF + 100 nF 退耦 |
| OLED | SSD1306 128×64，地址 `0x3C`，3.3 V 供电 |
| RGB LED | 板载 WS2812，数据脚 `GPIO48`（GRB，1 颗） |
| 按键 | 音量+ `GPIO40`、音量- `GPIO39`，按下接地（低电平有效） |
| 日志口 | 原生 USB-Serial/JTAG（`/dev/cu.usbmodem*`） |

### 软件相关（Software）

| 项目 | 版本 / 配置 |
|---|---|
| ESPHome | 2026.11.3 |
| 框架 | ESP-IDF 5.5.x（`framework.type: esp-idf`） |
| 板型 | `esp32-s3-devkitc-1`，`flash_size: 16MB` |
| 固件大小 | `scd40-oled.bin = 0xe1b60`（约 924 KB），app 分区余 89% |
| 资源占用 | RAM 31.6%（108,051 / 341,760 B），Flash 11.4%（924,395 / 8,126,464 B） |
| 校验结果 | `esphome config` 通过；`esphome compile` 成功，无新增告警 |
| 密钥管理 | `secrets.yaml`（gitignore，含 Wi-Fi、API 加密密钥、OTA/AP 密码）；`secrets.yaml.example` 为脱敏模板 |

### 已知限制（Known Limitations）

- 截止本版本，最新配置仅完成配置校验与完整编译，**尚未在实机烧录验证**；此前在你好小智板上检测到 SCD40（`0x62`）无 ACK，烧录前需确认接线与上电。
- SCD40 地址固定 `0x62`，同总线不可挂多颗；仅支持 3.3 V 供电。
- OLED 200 ms 全屏刷新在 100 kHz I²C 下每次约阻塞 90 ms，50 Hz 呼吸可能出现偶发跳步（最大约量程 7%）；可提升 I²C 至 400 kHz 或增大 `display_update_interval` 缓解。
- 呼吸参数为 HA 运行时调节并持久化到 Flash；`substitutions` 仅作为首次默认值，修改后不会覆盖 HA 中已保存的值（除非清除设备偏好）。
- 实体名称需带可区分 ASCII 片段，纯中文名会被 ESPHome 归一化冲突。
- 字体为 macOS 系统 Arial，仅供本地构建，公开分发请替换开源字体。

### 提交与版本信息（Release / Commit）

| 项目 | 值 |
|---|---|
| 版本号 | `v1.0.0`（Semantic Versioning） |
| 发布日期 | 2026-12-31 |
| 标签（Tag） | [`v1.0.0`](https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display/releases/tag/v1.0.0) |
| 提交（Commit） | [`810845b`](https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display/commit/810845b)（`v1.0.0` 标签指向的初始发布提交） |
| 仓库（Repository） | [Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display](https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display) |
| 对比链接 | [v1.0.0 初始版本](https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display/releases/tag/v1.0.0) |
| 发布说明 | [docs/RELEASE_NOTES_v1.0.0.md](docs/RELEASE_NOTES_v1.0.0.md) |

### 开发里程碑（Development Milestones）

以下为 v1.0.0 之前的开发迭代记录（未单独打标签）：

| 日期 | 里程碑 | 关键内容 |
|---|---|---|
| 2026-12-27 | 初版工程 | ESP32-S3 + SCD40 + SSD1306 128×32；两行显示 `CO2 / T`；config + compile 通过 |
| 2026-12-27 | 时钟与湿度 | 新增 SNTP 时间、湿度实体；第一行 `HH:MM:SS` + `CO2 xxxppm`，第二行 `T / H` |
| 2026-12-30 | 128×64 与按键 | 升级 SSD1306 128×64 四行布局；音量+ 开关屏、音量- 临时 IP |
| 2026-12-30 | 三行定稿 | 日期 `yyyy/mm/dd`、信号竖条、中文标签 + 大号数值、音量- 网络信息滚动 |
| 2026-12-31 | HA 开关 | 新增模板 `switch`「OLED 显示开关」，与音量+ 状态同步 |
| 2026-12-31 | RGB 状态灯 | WS2812 按 CO₂ 绿/橙/红分级，与 OLED 开关同步亮灭 |
| 2026-12-31 | 呼吸与可调 | 余弦呼吸亮度 20 fps → HA 三参数可调 → 刷新提升至 50 Hz |

---

[Unreleased]: https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display/compare/v1.0.0...HEAD
[v1.0.0]: https://github.com/Louiexu1986/ESP32-S3-dev-board-CO2-sensor-with-OLED-display/releases/tag/v1.0.0
