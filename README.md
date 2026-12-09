# 点支式玻璃幕墙四爪驳接 3D 装配节点（Vibe Coding 工程实践）

![Python](https://img.shields.io/badge/Python-标准库零依赖-3776AB?logo=python&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-在线3D交互-000000?logo=three.js&logoColor=white)
![Model](https://img.shields.io/badge/Model-DeepSeek--V4.1--Flash-4D6BFE)
![Check](https://img.shields.io/badge/干涉校核-0_非设计干涉-2EA043)

> **在线 3D 交互预览（无需下载，点击直接旋转 / 爆炸拆解 / X 轴剖切）：**  
> 👉 **[点击打开 3D 幕墙节点检视器](https://jiew7375-source.github.io/curtain-wall-spider-3d/)**

零传统重型 CAD 软件介入，在 Harness 工作区通过 2 轮自然语言对话驱动模型生成纯 Python 参数化建模脚本，按 1:1 毫米级建筑构造坐标输出 3D 装配体（**14 个零件分组 / 23.4K 三角面**），并在终端自动完成 **11 类 BOM 统计**与 **14 项同心度/间隙干涉校核**。

---


**1. 装配体尺寸标注与 X 轴剖切断面（验证螺栓、EPDM 垫片与玻璃配合）**
<img width="1371" height="1258" alt="image" src="https://github.com/user-attachments/assets/7fc24ab6-8905-47d5-8685-38cdf95d5e90" />



**2. 45% 爆炸图拆解（查看各构件层级与 12mm 硅酮十字胶缝）**
<img width="1376" height="1238" alt="image" src="https://github.com/user-attachments/assets/22c6ca17-6efc-4ea1-a6ba-9951fdb80207" />


---

## 两轮 Vibe Coding 迭代演化

| 轮次 | 核心工程指令与改动 | 模型规模与关键指标 |
| :--- | :--- | :--- |
| **V1 初版搭建** | 输入立柱、转接座耳板、四爪驳接件、4 块 6+12A+6 中空玻璃与 4 套 M20 沉头螺栓坐标；输出纯标准库 Python 脚本与 Three.js 检视器 | 13 零件分组 / 21.4K 三角面；支持爆炸图、零件高亮、线框切换 |
| **V2 构造深化** | 按幕墙柔性隔离规范补齐 4 件锥形 EPDM 隔离垫片与 12mm 十字耐候硅酮胶缝；网页新增 **X 轴剖切** 与 **关键尺寸标注** 开关 | 14 零件分组 / 23.4K 三角面；最大偏心 `0.000 mm`，金属-玻璃硬接触 `0 处` |

---

## 核心参数与自动校核摘要

* **总体包络尺寸：** `X[-346, 346]` × `Y[-400, 400]` × `Z[-210, 24] mm`
* **关键构造件：** `150×100×6` 矩形钢立柱（Q235B）、`SUS316` 四爪驳接件（`200×200` 孔距）、`6+12A+6` 中空钢化玻璃（`Ø32/Ø44` 沉头孔）、`A4-70` M20 沉头驳接螺栓组
* **自动化校核结论：** 4 组孔位全同心（`≤ 0.50 mm`）、EPDM 锥形垫片与 PA66 尼龙隔套实现完全柔性隔离、非设计干涉 `0 处`

---

## 仓库文件索引

| 文件名 | 用途说明 |
| :--- | :--- |
| [`build_curtain_wall_node.py`](./build_curtain_wall_node.py) | 零依赖 Python 参数化建模、OBJ/MTL 导出与终端 BOM/干涉校核脚本 |
| [`index.html`](./index.html) / [`curtain_wall_viewer.html`](./curtain_wall_viewer.html) | Three.js 单页 3D 交互检视器（GitHub Pages 入口） |
| [`curtain_wall_node.obj`](./curtain_wall_node.obj) / [`curtain_wall_node.mtl`](./curtain_wall_node.mtl) | 脚本生成的分组 3D 装配模型与材质文件 |
| [`点支式玻璃幕墙四爪驳接 3D 节点复盘报告.pdf`](./点支式玻璃幕墙四爪驳接%203D%20节点复盘报告.pdf) | 完整项目复盘、BOM 核验与两轮实机对比报告 |
| [`prompt.md`](./prompt.md) | 两轮自然语言完整提示词记录 |
| [`session_trajectory.jsonl`](./session_trajectory.jsonl) | Harness 导出的完整多轮对话与工具调用轨迹 |

---

## 本地运行方式

```bash
python build_curtain_wall_node.py
