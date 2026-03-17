# GP2040-CE GPIO Config

## 说明

本文档用于整理 `shirllen-hitbox` 与 `shirllen-hitbox-usb-host` 两个版本在 `GP2040-CE` 中的 GPIO 配置参考。

本项目使用的固件为开源固件 `GP2040-CE`：

- 上游仓库：[GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE)

当前仓库不包含可直接导入的配置备份文件，因此本文档主要提供：

- GPIO 对照表
- `GP2040-CE` Web Config 配置建议
- 当前仍需人工核对的部分

## 主版本：`shirllen-hitbox`

以下对照表根据仓库内主版本原理图整理，可作为当前最可靠的配置参考。

### GPIO 对照表

| GPIO | 原理图信号 | 说明 |
| --- | --- | --- |
| `GP2` | `UP` | 方向上 |
| `GP3` | `DOWN` | 方向下 |
| `GP4` | `RIGHT` | 方向右 |
| `GP5` | `LEFT` | 方向左 |
| `GP6` | `Y` | 功能键 |
| `GP7` | `X` | 功能键 |
| `GP8` | `RT` | 功能键 |
| `GP9` | `LT` | 功能键 |
| `GP10` | `A` | 功能键 |
| `GP11` | `B` | 功能键 |
| `GP12` | `RB` | 功能键 |
| `GP13` | `LB` | 功能键 |
| `GP18` | `LS` | 附加键 |
| `GP19` | `RS` | 附加键 |
| `GP16` | `SELECT` | 菜单键 |
| `GP17` | `START` | 菜单键 |

### 预留 / 未使用引脚

| GPIO | 用途 |
| --- | --- |
| `GP0` | `SDA`，预留 |
| `GP1` | `SCL`，预留 |
| `GP14` | 未使用 |
| `GP15` | 未使用 |
| `GP20` | 未使用 |
| `GP21` | 未使用 |
| `GP22` | 未使用 |
| `GP26` | 未使用 |
| `GP27` | 未使用 |
| `GP28` | 未使用 |

### GP2040-CE 配置建议

- 将方向键直接映射为 `UP / DOWN / LEFT / RIGHT`
- 将 `START` 和 `SELECT` 分别映射到对应菜单键
- 将 `LS`、`RS` 作为附加键使用
- `A / B / X / Y / LB / RB / LT / RT` 可按你希望的逻辑顺序配置为主要功能键

## USB Host 版本：`shirllen-hitbox-usb-host`

以下对照表根据仓库内 `usb-host` 版本原理图整理。

### GPIO 对照表

| GPIO | 原理图信号 | 说明 |
| --- | --- | --- |
| `GP2` | `UP` | 方向上 |
| `GP3` | `DOWN` | 方向下 |
| `GP4` | `RIGHT` | 方向右 |
| `GP5` | `LEFT` | 方向左 |
| `GP6` | `A` | 功能键 |
| `GP7` | `B` | 功能键 |
| `GP8` | `RT` | 功能键 |
| `GP9` | `LT` | 功能键 |
| `GP10` | `X` | 功能键 |
| `GP11` | `Y` | 功能键 |
| `GP12` | `RB` | 功能键 |
| `GP13` | `LB` | 功能键 |
| `GP19` | `LS` | 附加键 |
| `GP20` | `RS` | 附加键 |
| `GP16` | `BACK` | 菜单键 |
| `GP17` | `START` | 菜单键 |
| `GP26` | `HOSTD+` | USB Host 相关信号 |
| `GP27` | `HOSTD-` | USB Host 相关信号 |

### 预留 / 未使用引脚

| GPIO | 用途 |
| --- | --- |
| `GP0` | `SDA`，预留 |
| `GP1` | `SCL`，预留 |
| `GP14` | 未使用 |
| `GP15` | 未使用 |
| `GP21` | 未使用 |
| `GP22` | 未使用 |
| `GP28` | 未使用 |

## 配置流程建议

1. 先根据本文档填写 GPIO
2. 在 `GP2040-CE` Web Config 中保存临时配置
3. 通电后逐个测试所有按键
4. 对不符合手感习惯的功能键顺序再做逻辑调整
5. 导出最终配置备份