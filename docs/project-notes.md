# Project Notes

## 项目定位

这是一个面向街机格斗游戏场景的自制 `Hitbox` 控制器项目，核心思路是用低成本 `RP2040` 硬件配合 `GP2040-CE` 固件，做一块结构简单、容易加工、适合个人打样的控制器。

主版本采用：

- 全尺寸按键布局
- 矮轴热插拔
- 亚克力堆叠结构
- 外露式 Pico 主控安装

派生版本引入了 `USB` 主机端口，用以完成主机验证。

## 设计特点

### 1. 结构简单

项目没有引入屏幕、灯效或复杂外设，重点放在按键输入和外壳结构上。带来了以下优点：

- 打样成本更低
- 焊接门槛更低
- 故障点更少
- 便于维护和修改

### 2. 适合个人制作

这套方案的核心物料都比较常见：

- Pico 主控
- 矮轴
- 矮轴热插拔轴座
- 亚克力板材
- 常规螺丝

对个人项目来说，这种材料体系比专用控制器方案更容易采购，也更适合反复试错。

### 3. 固件生态成熟

固件使用 `GP2040-CE`

具体信息请以其上游仓库为准

## 主版本说明

`shirllen-hitbox` 为该项目的初始版本

特征：

- 外形尺寸约 `20 x 13.5 cm`
- 使用 `Type-C` 版本 Pico
- 采用透明亚克力堆叠结构
- 顶层使用圆孔面板
- 内层使用多层方孔定位结构

参考图：

![Front view](gallery/shirllen-hitbox-front-view.jpg)
![Bottom view](gallery/shirllen-hitbox-bottom-view.jpg)

## 亚克力结构

主版本使用多层亚克力堆叠来实现固定、限位和面板支撑。

主版本使用的叠层厚度为：

1. `1 mm` 底层
2. `2 mm` 方孔层
3. PCB
4. `2 mm` 方孔层
5. `3 mm` 方孔层
6. `5 mm` 圆孔面板层

参考图：

![Acrylic layers](gallery/acrylic-layer-layout.png)
![22 mm opening](gallery/top-panel-opening-22mm.png)
![27 mm opening](gallery/top-panel-opening-27mm.png)

## 用料

用料如下：

- `Raspberry Pi Pico`，推荐 `Type-C`
- 矮轴轴体
- 兼容的矮轴热插拔轴座
- `24 mm` 和 `30 mm` Hitbox 键帽
- `M2` 对锁螺丝
- 亚克力板材

参考图：

![Pico and switches](gallery/parts-pico-and-switches.png)
![Hotswap sockets](gallery/parts-low-profile-hotswap-sockets.png)
![M2 screws](gallery/parts-m2-screws.png)

## 工程资料

仓库中保留了 `立创EDA` 源工程文件，因此后续可以直接继续修改 PCB

参考截图：

![EasyEDA schematic](gallery/easyeda-schematic-view.png)
![EasyEDA PCB layout](gallery/easyeda-pcb-layout-view.png)

## 外观与尺寸

主版本整体比较薄，厚度控制偏向便携和桌面使用。

参考图：

![Size comparison](gallery/size-comparison-with-switch.jpg)
![Thickness side profile](gallery/thickness-side-profile.jpg)
![L-shaped cable example](gallery/l-shaped-usb-cable-example.jpg)