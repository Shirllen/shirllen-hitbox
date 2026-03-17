# Hitbox RP2040 Hardware Project

English version: [README.en.md](README.en.md)

一个基于 `Raspberry Pi Pico / RP2040` 与 `GP2040-CE` 的 `Hitbox` 控制器硬件项目仓库。

该仓库保存有硬件设计资料、生产文件、外壳图纸和项目文档。

## 项目概览

该仓库主要包含两套硬件变体：

- `shirllen-hitbox`
  主参考版本
- `shirllen-hitbox-usb-host`
  派生版本，带有 `USB` 主机端口。

项目整体特征：

- 主控平台为 `RP2040 / Raspberry Pi Pico`
- 固件使用 `GP2040-CE`
- 采用矮轴热插拔方案
- 使用亚克力堆叠外壳
- 面向自制 Hitbox 控制器

## 固件

本项目使用开源固件 `GP2040-CE`。

- 上游仓库：[GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE)

本仓库不包含 `GP2040-CE` 固件源码或发布文件，固件获取、刷写方式和版本选择请以上游仓库为准。

## 仓库内容

- `hardware/variants/*/pcb-source/`
  `立创EDA` 源工程文件
- `hardware/variants/*/pcb-fabrication/`
  PCB 打板用 `Gerber` 压缩包
- `hardware/variants/*/case/`
  亚克力外壳图纸
- `docs/bom.md`
  物料清单
- `docs/assembly-guide.md`
  装配说明
- `docs/gp2040-ce-config.md`
  `GP2040-CE` GPIO 与配置说明
- `docs/project-notes.md`
  项目说明
- `docs/gallery/`
  项目参考图片和工程截图

## 目录结构

```text
.
├── README.md
├── README.en.md
├── docs
│   ├── assembly-guide.md
│   ├── bom.md
│   ├── en
│   ├── gallery
│   ├── gp2040-ce-config.md
│   ├── project-notes.md
└── hardware
    └── variants
        ├── shirllen-hitbox
        │   ├── case
        │   ├── pcb-fabrication
        │   └── pcb-source
        └── shirllen-hitbox-usb-host
            ├── case
            ├── pcb-fabrication
            └── pcb-source
```

## 版本说明

### `shirllen-hitbox`

该项目的初始版本。

- PCB 源工程：
  `hardware/variants/shirllen-hitbox/pcb-source/easyeda-pro-project-2026-03-18.epro2`
- PCB 打板文件：
  `hardware/variants/shirllen-hitbox/pcb-fabrication/pcb-gerber-2025-02-04.zip`
- 亚克力图纸：
  `hardware/variants/shirllen-hitbox/case/acrylic-case-panels.dwg`

特征：

- 全尺寸 Hitbox 布局
- 低成本方案
- 矮轴热插拔
- 无灯光、无屏幕显示
- 使用 `Type-C` 的 Pico 板
- 外形尺寸约 `20 x 13.5 cm`

### `shirllen-hitbox-usb-host`

该项目的派生硬件版本。

- PCB 源工程：
  `hardware/variants/shirllen-hitbox-usb-host/pcb-source/easyeda-pro-project-2026-03-18.epro2`
- PCB 打板文件：
  `hardware/variants/shirllen-hitbox-usb-host/pcb-fabrication/pcb-gerber-2025-12-24.zip`
- 亚克力图纸：
  `hardware/variants/shirllen-hitbox-usb-host/case/acrylic-case-panels.dwg`

已知信息：

- 带 `USB` 主机端口
- 布局结构与初始版本不同，同时有”w跳“和”空格跳“

## 制作流程

### 1. 下单 PCB

将对应版本目录中的 `pcb-gerber-*.zip` 直接上传给 PCB 厂商。

下单前建议确认：

- 板框识别正常
- 钻孔无异常
- 板厚、阻焊颜色、表面处理符合预期

### 2. 加工亚克力外壳

将对应版本的 `DWG` 文件发送给亚克力加工或激光切割商家。

主版本的亚克力层叠结构可参考 [docs/project-notes.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/project-notes.md)。

### 3. 焊接和装配

主要材料包括：

- `Raspberry Pi Pico`
- 矮轴轴体
- 矮轴热插拔轴座
- `24 mm` / `30 mm` 键帽
- `M2` 螺丝
- 亚克力外壳各层

完整装配流程可参考 [docs/assembly-guide.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/assembly-guide.md)。

### 4. 刷入 `GP2040-CE`

流程：

1. 使 Pico 进入 `BOOTSEL` 模式
2. 刷入适配 `RP2040` 的 `GP2040-CE` 固件
3. 保存并导出配置备份

## 图片资料

项目图片统一存放在 `docs/gallery/`。

示例：

![Front view](docs/gallery/shirllen-hitbox-front-view.jpg)
![Bottom view](docs/gallery/shirllen-hitbox-bottom-view.jpg)

## 补充文档

- 物料清单：[docs/bom.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/bom.md)
- 装配说明：[docs/assembly-guide.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/assembly-guide.md)
- GP2040-CE 配置：[docs/gp2040-ce-config.md](/Users/gongtianhao/Hub/MyProject/hitbox/docs/gp2040-ce-config.md)

## License

除非另有说明，本仓库中的硬件设计资料以 `CERN-OHL-S-2.0` 方式发布，见 [LICENSE](/Users/gongtianhao/Hub/MyProject/hitbox/LICENSE)。
