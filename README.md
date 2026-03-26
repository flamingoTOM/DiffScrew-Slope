# DiffScrew-Slope

**差动螺旋-斜面微动装置** | Differential Screw & Inclined Plane Micro-Motion Device

![machine](pic/machine.png)

> 武汉理工大学《仪器仪表机构零件及工艺课程设计》课程设计作品
> Wuhan University of Technology — Instrument Mechanism Components & Process Course Design

---

## 项目简介 | Overview

本项目设计了一款**差动螺旋-斜面微动装置**，可用于显微镜载物台高度微调、细准焦螺旋及其他精密仪器的微动调节。装置将差动式螺旋微调机构与斜面机构相结合，实现了高传动比、高灵敏度的精密微动控制。

This project presents a **Differential Screw & Inclined Plane Micro-Motion Device** for precision micro-adjustment in optical instruments (e.g., microscope stage focusing). It combines a differential screw mechanism with an inclined plane to achieve a high transmission ratio and sub-micron sensitivity.

---

## 工作原理 | Working Principle

转动手轮时，螺杆带动差动螺母产生螺距差位移（`L = PhA − PhB`），差动螺母驱动斜面推杆，斜面将水平运动转换为竖直方向的微量位移输出。弹簧提供预紧力以消除空回误差。

When the handwheel rotates, the differential screw converts rotation into a displacement equal to the difference of two thread pitches. The inclined plane then redirects this horizontal motion into a precise vertical output, while a preloaded spring eliminates backlash.

```
手轮旋转 → 差动螺旋传动 → 斜面转向放大 → 顶杆竖向微动输出
Handwheel → Differential screw → Inclined plane redirection → Vertical micro-displacement
```

---

## 技术参数 | Specifications

| 参数 | 值 |
|---|---|
| 微动范围 | 0 ~ 1 mm |
| 螺杆每转微动量 | 0.1 mm |
| 最小分度值 | 0.0001 mm |
| 最小微动量 (Smin) | 2.778 × 10⁻⁴ mm |
| 传动比 | 2000:1° ~ 3000:1° |
| A 段螺纹 | M12 × 1.5 - 6h |
| B 段螺纹 | M16 × 2 - 6h |
| 斜面倾角 | θ = arctan(0.2) ≈ 11.32° |
| 手轮直径 | Φ46 mm，100 刻度格 |
| 弹簧参数 | d=3 mm，D=20 mm，H₀=60 mm |

---

## 结构组成 | Assembly

装置由以下 14 个主要零件组成：

| 件号 | 零件名称 | 材料 |
|---|---|---|
| 1 | 箱体外壳 | QT40-17 球墨铸铁 |
| 2 | 固定螺母 | 锡青铜 |
| 3 | 螺钉 | 标准件 |
| 4 | 调零导杆 | — |
| 5 | 手轮 | — |
| 6 | 螺钉 | 标准件 |
| 7 | 螺杆 | 9Mn2V 合金钢，HRC 45-55 |
| 8 | 斜面螺母 | 65Mn 合金钢，229HB |
| 9 | 弹簧滑动套筒 | — |
| 10 | 弹簧套筒 | — |
| 11 | 弹簧 | — |
| 12 | 顶杆 | — |
| 13 | 弹簧 | — |
| 14 | 顶杆套筒 | — |

---

## 文件结构 | File Structure

```
DiffScrew-Slope/
├── pic/                    # 实物照片与截图 / Photos & screenshots
│   └── machine.png         # 封面图（实物 + 装配图）
├── step_model/             # Autodesk Inventor 三维模型 / 3D models
│   ├── 部件1.iam           # 整体装配体 / Full assembly
│   ├── 部件1.stp           # STEP 格式导出 / STEP export
│   ├── 部件1.fbx           # FBX 格式导出 / FBX export
│   ├── 1-外壳.ipt
│   ├── 2-手轮侧外壳盖.ipt
│   ├── 3-差动螺母.ipt
│   ├── 4-手轮.ipt
│   ├── 5-调零导杆.ipt
│   ├── 6-斜面.ipt
│   ├── 7-弹簧侧外壳盖.ipt
│   ├── 8-弹簧顶套.ipt
│   ├── 9-顶盖.ipt
│   ├── 10-微动.ipt
│   └── ...
├── 3D_model/               # STL 打印文件 / STL files for 3D printing
│   ├── 1-外壳.stl
│   ├── 3-差动螺母.stl
│   ├── 6-斜面.stl
│   └── ...
├── CAD/                    # AutoCAD 工程图 / Engineering drawings
│   └── 装配图.dwg
├── CAD_pdf/                # PDF 工程图 / PDF drawings
│   ├── 装配图.pdf
│   └── 1-外壳.pdf
├── reference/              # 设计参考资料 / Reference materials
└── 说明书.pdf              # 完整设计说明书 / Full design report
```

---

## 设计亮点 | Design Highlights

- **双重减速**：差动螺旋与斜面串联，实现超高传动比，最小微动量达 2.778×10⁻⁴ mm
- **弹簧消隙**：压缩弹簧预紧，消除螺纹传动空回误差
- **调零机构**：调零导杆配合紧固螺钉，可对装置零点进行现场调节
- **全套工程图纸**：含装配图（CAD/PDF）及主要零件图
- **三维建模验证**：使用 Autodesk Inventor 完成三维建模与装配仿真，STL 文件可直接用于 3D 打印原型验证

---

## 工具与软件 | Tools & Software

- **三维建模**：Autodesk Inventor
- **工程制图**：AutoCAD
- **3D 打印验证**：FDM (STL files provided)

---

## 课程信息 | Course Info

| 项目 | 信息 |
|---|---|
| 学校 | 武汉理工大学 |
| 学院 | 机电工程学院 |
| 专业 | 测控技术与仪器 |
| 课程 | 仪器仪表机构零件及工艺课程设计 |
| 设计时间 | 2024 年 6-7 月 |

---

## 许可证 | License

本项目以学习与交流为目的开源，欢迎参考与讨论。
This project is open-sourced for educational and reference purposes.
