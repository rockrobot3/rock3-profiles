# profiles —— 装配单（能力格绑定真值）

本目录是"这台机器启用哪些能力、绑定到哪些件"的**纯数据**真值：零逻辑、零代码路径。
装载期由 rrd `--profile` 读取并逐格校验（缺格点名拒启动，fail-closed）；形状与
在册性由 `rock3-base/runtime/services/rr-registry/tests/contract/profile_*.rs` 钉死——新增/删除
一份装配单必须同批改那条 pin，否则契约测试红。

## 名册

`index.toml`（`schema = 1`）是装配单目录索引：每份装配单一条 `[[profile]]`，字段
`name` / `kind` / `mode` / `machine` / `file`，`file` 为仓根相对路径。四类落位：

| 目录 | kind | 说明 |
|---|---|---|
| `reference/` | `reference` | 参考机基线 |
| `products/` | `product` | 整机产品档（单板全链 / 末梢自治） |
| `rigs/` | `rig` | 台架编排档（宿主 + 板端点 + 双板） |
| `variants/` | `variant` | 发行版快路与裁剪变体 |

`index.toml` 现登记 **11 份**装配单（reference 3 / product 2 / rig 4 / variant 2）：

| 文件 | 形态 | mode | 说明 |
|---|---|---|---|
| `reference/default.toml` | RK3566 参考机 | host | 13 条绑定（body 9 + cognition 4），六模块全启用，全绑定基线 |
| `reference/spacemit-k1.toml` | 进迭时空 K1 演练档 | host | 4 条绑定（cognition 4），只启 rr3-brain；body/外设末梢待真板，不虚构配置 |
| `reference/spacemit-k3.toml` | 进迭时空 K3 骨架/演练档 | host | 4 条绑定（cognition 4），只启 rr3-brain；body/外设末梢待真板，不虚构配置 |
| `variants/distro.toml` | 发行版快路 | host | 13 条绑定（body 9 + cognition 4），与 default 同绑定面，硬件值按发行版档 |
| `rigs/pi4b-host.toml` | Pi 宿主 | host | 本机回放 + 显示 + WiFi + 认知；无 capture/vad/servo |
| `products/pi4b-solo.toml` | **Pi 4B 单板全链** | host | 本机麦、本机声卡、本机 pan 舵机、本机 OLED；独立整机 |
| `rigs/pi4b-board.toml` | Pi 当板端点 | rtos | rtos 双轴档，经桥与宿主配合（双板台架形态） |
| `rigs/pi4b-host-esp32-classic.toml` | 双板台架 | host | Pi 宿主 + classic 末梢，测试台架，不是目标形态 |
| `rigs/pi4b-host-esp32s3.toml` | 双板台架 | host | 同上，S3 末梢 |
| `variants/esp32-mini.toml` | 桥接微型 | rtos | 三格（capture/vad/servo），链路与认知都在宿主 |
| `products/esp32s3-mini.toml` | S3 末梢/自治档 | rtos | 板载双麦与双轴舵机；单板全链档的基座 |

## 规则

- 每份装配单顶层带 `machine = "<机型名>"`：rrd 据此定位
  `rock3-hardware/machines/<机型名>.toml` 与 `rock3-hardware/machines/axis/`，缺键即拒；命令行
  `--machine <名>` 可覆盖（物理机器 ≠ 装配档名时用）。

- `schema_version = 5`，`[runtime]` 段必填（缺即红）；字段字典唯一真源是
  [`../rock3-base/runtime/services/rr-registry/src/module.schema.toml`](../rock3-base/runtime/services/rr-registry/src/module.schema.toml)。
- **段形状**（2026-11-27 批85 逐份对表，现随新增档同步）：`[runtime]`（必填）→ `[platform]` →
  `[supplies]`（含 `[[supplies.domain]]` / `[supplies.budget]`）→ `[bindings]` →
  `[hardware]`（含 `[[pin]]`）→ `[enabled_slots]` → `[slots]`。**可缺的段以 rrd 解析器真值为准**：
  `[os]` 解析器不读（route 轴是 Linux 底座镜像路线，rtos 档不适用，缺省须在文件里写明理由，
  两份 MCU 装配单都这么写）；`[hardware]` 可选（`rrd/src/profile/parse/hardware.rs`：纯 sim /
  无硬件格形态可不给，如 `reference/spacemit-k1.toml`、`reference/spacemit-k3.toml` 只走
  cognition 四格软件面）；`[[pin]]` 亦可选（`parse/pins.rs`：无物理引脚绑定的形态不给）。
  除上述外，`[runtime]` / `[platform]` / `[supplies]`（含 domain 与 budget）/ `[bindings]` /
  `[enabled_slots]` / `[slots]` 缺失均算形状不合，fail-closed。
- 能力格坐标唯一真源是 [`../rock3-contracts/capability/slots.toml`](../rock3-contracts/capability/slots.toml)；装配单只能
  引用在册格位，不能自造名字。
- 每个芯片平台是**独立开发板**，没有主/副板：单板形态各自一份装配单，双板档只作台架。
- **未在册/评估中**：ESP32 系列扩展（C3/C6/S2 等）与树莓派同族（Pi 5 等）当前无装配单，
  不套用既有档位；评估立项后另建对应档与形状 pin。
- 部署档选择（哪份装配单装到哪台机器）由内部文档叶维护；本仓只声明装配单事实。
