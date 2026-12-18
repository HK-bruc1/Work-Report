# 深圳市兴荣兴电子有限公司 — 产品规格书 (SPEC)

> **型号 (P/N):** `XR-PT0807-GRB` (七彩外控闪灯-幻彩 GRB)\
> **地址:** 广西梧州市工业园区二路6号\
> **状态:** PRELIMINARY

---

## 1. 样品承认书 (SAMPLE APPROVAL SHEET)

* **产品描述 (DESCRIPTIONS):**
  * $2.1 \times 1.8 \times 0.80\text{ mm}$ SMD LED
  * **发光颜色 (Emitting Color):** GRB 幻彩
  * **胶体颜色 (Lens Color):** Water Clear (透明)
* **客户名称 (CUSTOMER):**
* **我司料号 (MASON P/N):** `XR-PT0807-GRB幻彩`
* **客户料号 (CUSTOMER P/N):**

### 客户承认签章 (CUSTOMER APPROVED SIGNATURES)

| APPROVED BY | CHECKED BY |
| :---: | :---: |
| <br> | <br> |

---

## 2. 产品概述 (Overview)

> **⚠️ ATTENTION:** OBSERVE PRECAUTIONS FOR HANDLING ELECTROSTATIC DISCHARGE SENSITIVE DEVICES (静电敏感器件，请注意静电防护)

### 2.1 产品特点 (Features)

* $2.1\text{ mm} \times 1.8\text{ mm}$ 贴片式 (SMT) LED，厚度 $0.8\text{ mm}$
* 包装规格 (PACKAGE): $3000\text{ PCS/REEL}$
* 符合 RoHS 环保标准 (RoHS COMPLIANT)

### 2.2 应用与特性 (Applications)

* **电源输入电压:** $3.5\sim5.5\text{ V}$
* **RGB 输出灰度等级:** 256 级
* **RGB 上电状态:** 默认关闭
* **数据传输:** 数据串联传输，级联数据整形后输出，数据发送速率：$800\text{ Kbps}$
* **应用领域:** 幻彩软硬灯条、像素屏、异形屏、室内装饰照明、室外情景照明、穿戴礼服等

---

## 3. 外形尺寸与焊盘推荐 (Package Dimensions)

### 3.1 引脚定义 (Pinout)

* **DIN:** 数据输入 (Data Input)
* **VDD:** 电源正极 (Power Supply)
* **GND:** 电源负极 (Ground)
* **DO:** 数据输出 (Data Output)


* **外形尺寸 (长 $\times$ 宽):** $2.1 \pm 0.05 \times 1.8 \pm 0.05$
* **总高度:** $0.84 \pm 0.05$（基板厚度：$0.28 \pm 0.05$）
* **发光区长度:** $1.3 \pm 0.05$
* **底部焊盘尺寸:** 长度 $0.5 \pm 0.05$，间距 $1.0 \pm 0.05$，宽度 $0.7$，同侧焊盘间隙 $0.2$
* **推荐 PCB 焊盘尺寸:**
  * 水平方向: $1.05 \pm 0.05$（焊盘宽） / $1.10 \pm 0.05$（中间间距） / $1.05 \pm 0.05$（焊盘宽）
  * 垂直方向: $0.85 \pm 0.05$（焊盘高） / $0.40 \pm 0.05$（上下间距）

**Notes:**

1. All dimensions are in millimeters. (所有尺寸单位均为毫米)
2. Tolerance is $\pm 0.15$ unless otherwise noted. (未标注公差均为 $\pm 0.15\text{ mm}$)
3. Specifications are subject to change without notice. (规格如有变更，恕不另行通知)

---

## 4. 选型指南与光电参数

### 4.1 器件选型指南 (Device Selection Guide)

| Part No. | Chip Material | Emitted Color | Lens Color |
| :--- | :--- | :--- | :--- |
| **XR-PT0807-GRB** | InGaN | Blue | Water Clear |
|  | AlGaInP | RED |  |
|  | InGaN | GREEN |  |

| PARAMETER (参数) | Symbol (符号) | Conditions (条件) | Min. | Typ. | Max. | Unit |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| 晶片工作电压 | $V_{DD}$ | — | $3$ | $4.5$ | $5.5$ | $\text{V}$ |
| 静态工作电流 | $I_{DD}$ | — | — | $0.5$ | — | $\text{mA}$ |
| OUT 输出电流 | $I_{OH}$ | — | — | $-40$ | — | $\text{mA}$ |
| OUT 灌电流 | $I_{OL}$ | — | — | $40$ | — | $\text{mA}$ |
| 储存温度 | $T_{STG}$ | — | $-40$ | — | $85$ | $^\circ\text{C}$ |
| 工作温度 | $T_{emp}$ | — | $0$ | $25$ | $60$ | $^\circ\text{C}$ |
| 抗静电 | HBM ESD | — | $2$ | — | — | $\text{KV}$ |

### 4.3 电气工作参数

> 若无特殊说明，测试条件为 $V_{DD} = 5\text{ V}$，$T_A = 25^\circ\text{C}$。

| 符号 | 参数 | 测试条件 | 最小值 | 典型值 | 最大值 | 单位 |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| $V_{DD}$ | 芯片电源电压 | — | $3.5$ | — | $5.5$ | $\text{V}$ |
| $I_{DD}$ | 静态电流 | $V_{DD} = 5\text{ V}$, $I_{OUT}$ "OFF" | — | $0.45$ | — | $\text{mA}$ |
| $V_{IH}$ | 输入信号阈值电压 (高) | DIN 输入高电平 | $3.1$ | — | — | $\text{V}$ |
| $V_{IL}$ | 输入信号阈值电压 (低) | DIN 输入低电平 | — | — | $1.5$ | $\text{V}$ |
| $I_{OH}$ | DOUT 输出电流 | DOUT 输出高，串接 $100\ \Omega$ 电阻至 GND | — | $-14$ | — | $\text{mA}$ |
| $I_{OL}$ | DOUT 灌电流 | DOUT 输出低，电源对 DOUT 灌电流 | — | $14$ | — | $\text{mA}$ |
| $V_{DS}$ | OUT R/G/B 恒流拐点电压 | $I_{OUT} = 11.5\text{ mA}$ | — | $0.6$ | — | $\text{V}$ |
| $\%VS.V_{DS}$ | OUT R/G/B 输出电流变化量 | $I_{OUT} = 11.5\text{ mA}$, $V_{DS} = 1.0 \sim 3.0\text{ V}$ | — | $0.5$ | — | $\%$ |
| $\%VS.V_{DD}$ | OUT R/G/B 输出电流变化量 | $I_{OUT} = 11.5\text{ mA}$, $V_{DD} = 4.5 \sim 5.5\text{ V}$ | — | $0.5$ | — | $\%$ |
| $\%VS.T_A$ | OUT R/G/B 输出电流变化量 | $I_{OUT} = 11.5\text{ mA}$, $T_A = -40 \sim +85^\circ\text{C}$ | — | $5.0$ | — | $\%$ |
| $I_{leak}$ | OUT R/G/B 端口漏电流 | $V_{DS} = 11\text{ V}$, $I_{OUT}$ "OFF" | — | — | $1$ | $\mu\text{A}$ |

---

## 5. 数据通信协议

### 5.1 编码描述

本 LED 协议采用的是**单极性归零码**，每一个码元都必须有低电平。本协议的每个码元起始为高电平，高电平时间宽度决定“0”码或者是“1”码。

```text
码元周期 T:  |<------------------ T ------------------>|

0码:         +------+
             | T0H  |              T0L
             +      +----------------------------------+

1码:         +-----------------------------+
             |            T1H              |    T1L
             +                             +-----------+

RESET码:     +-----------------------------------------+
                                TRST (低电平)
```

#### DICE 归零码数据通信协议时序表

| 符号 | 描述 | 最小值 | 典型值 | 最大值 | 容许误差 | 单位 |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| $T$ | 码元周期 | $1.2$ | — | — | — | $\mu\text{s}$ |
| $T_{0H}$ | 0码，高电平时间 | — | $0.3$ | — | $\pm 0.05$ | $\mu\text{s}$ |
| $T_{1H}$ | 1码，高电平时间 | — | $0.9$ | — | $\pm 0.05$ | $\mu\text{s}$ |
| $T_{0L}$ | 0码，低电平时间 | — | $0.9$ | — | $\pm 0.05$ | $\mu\text{s}$ |
| $T_{1L}$ | 1码，低电平时间 | — | $0.3$ | — | $\pm 0.05$ | $\mu\text{s}$ |
| $T_{RST}$ | RESET码，低电平时间 | $200$ | — | — | — | $\mu\text{s}$ |

### 5.2 协议数据格式

数据帧结构：`TRST` + 第一颗芯片 24bits 数据 + 第二颗芯片 24bits 数据 + $\cdots$ + 第 N 颗芯片 24bits 数据 + `TRST`

* **24-bit 灰度数据结构:** 高位在前 (MSB First)，按照 **G-R-B** 的顺序发送（`bit23` $\rightarrow$ `bit0`）：

| G7 | G6 | G5 | G4 | G3 | G2 | G1 | G0 | R7 | R6 | R5 | R4 | R3 | R2 | R1 | R0 | B7 | B6 | B5 | B4 | B3 | B2 | B1 | B0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |

### 5.3 系统拓扑图 (级联方式)

```text
GND  ------------+-----------+-----------+-----------+---
                 |           |           |           |
DIN  ------> [DIN GND]   [DIN GND]   [DIN GND]   [DIN GND]
             [ LED1  ]   [ LED2  ]   [ LED3  ]   [LED...N]
             [VDD  DO]-->[VDD  DO]-->[VDD  DO]-->[VDD  DO]-->
                 |           |           |           |
VDD  ------------+-----------+-----------+-----------+---
```

### 5.4 各芯片输入数据流 (以 4 颗芯片为例)

* **芯片 1:** `TRST` $\rightarrow$ 第一组数据 $\rightarrow$ 第二组数据 $\rightarrow$ 第三组数据 $\rightarrow$ 第四组数据 $\rightarrow$ `TRST` $\rightarrow$ 第一组数据 $\rightarrow$ 第二组数据 $\cdots$
* **芯片 2:** `TRST` $\rightarrow$ 第二组数据 $\rightarrow$ 第三组数据 $\rightarrow$ 第四组数据 $\rightarrow$ `TRST` $\rightarrow$ 第二组数据 $\cdots$
* **芯片 3:** `TRST` $\rightarrow$ 第三组数据 $\rightarrow$ 第四组数据 $\rightarrow$ `TRST` $\cdots$

### 5.5 分档说明 (Remarks)

If special sorting is required (e.g. binning based on forward voltage, luminous intensity, or chromaticity), the typical accuracy of the sorting process is as follows:

1. **Chromaticity Coordinates (色坐标):** $\pm 0.01$
2. **Luminous Intensity (光强):** $\pm 15\%$
3. **Forward Voltage (正向电压):** $\pm 0.1\text{ V}$

---

## 6. 回流焊温度曲线 (Soldering Profile)

* **升温速率 (常温至 $150^\circ\text{C}$):** $4^\circ\text{C}/\text{s}$ Max
* **预热阶段 ($150^\circ\text{C} \sim 180^\circ\text{C}$):** $60 \sim 120\text{ s}$
* **回流升温速率 ($180^\circ\text{C}$ 以上):** $3^\circ\text{C}/\text{s}$ Max
* **液相线以上时间 ($> 220^\circ\text{C}$):** $10 \sim 50\text{ s}$
* **峰值温度:** $255^\circ\text{C}$ ($10\text{ s}$ Max)
* **降温速率:** $6^\circ\text{C}/\text{s}$ Max

---

## 7. 编带规格 (Tape Specifications)

* **单位 (Units):** $\text{mm}$
* **行进方向 (Progressive direction):** 从左向右
* **载带宽度:** $8.0 \pm 0.03$
* **定位孔直径:** $\varnothing 1.5 \pm 0.1$，孔间距 $4.0$，距边缘 $1.75$
* **料穴中心距定位孔中心:** 水平 $2.0 \pm 0.05$，垂直 $3.5 \pm 0.05$
* **料穴间距:** $4.0$
* **料穴尺寸:** 宽 $2.1$，长 $2.4$，深 $1.0$，底孔直径 $\varnothing 1.0 \pm 0.1$，载带厚度 $0.23$

---

## 8. 注意事项 (CAUTIONS)

### 8.1 储存 (Storage)

* 为防止产品吸湿，建议将其存放在带有干燥剂的干燥箱（或防潮柜）中。否则建议在以下环境中储存：温度 $5^\circ\text{C} \sim 30^\circ\text{C}$，湿度最大 $60\%\text{ RH}$。
* **开封后注意事项:** 由于 SMD LED 在焊接时界面分离可能会影响透光效率导致光强下降，请注意：
  * a. 开封并贴装后，应尽快进行焊接。
  * b. 剩余物料保存条件：温度 $5^\circ\text{C} \sim 40^\circ\text{C}$，湿度低于 $30\%$。
* 若开封超过 1 周，或干燥剂湿度指示卡变色，使用前需在 $60^\circ\text{C} \pm 3^\circ\text{C}$ 条件下烘烤 $10 \sim 12\text{ hr}$。

### 8.2 静电防护 (ESD - Electrostatic Discharge)

静电或电涌会损坏 LED，以下措施可降低 ESD 损坏的风险：

* 所有生产机械和测试仪器必须可靠接地。
* 操作 LED 时请佩戴防静电手环或防静电手套。
* 生产区域湿度保持在 $50\%$ 或以上。
* 运输和储存时使用防静电包装。

### 8.3 硫化防护

请避免在高浓度硫或含硫气体的环境中使用，因为硫化会导致芯片电阻断路或接触不良。