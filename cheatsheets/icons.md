# PC-DMIS CAD++ 2020 R1 图标大全
2026-12-27 按现场照片和官方 2020.1 文档整理。网站版在「图标大全」页，可搜索。

## 先记住一条线
图标不是单独用的，干活顺序是：文件 → 测头/角度 → 手动采点 → 建坐标系 → 安全距离 → 自动特征 → 构造 → 评价 → 报告。照片里最上面一排是视图，第二排是模式和图形，第三排是自动特征，第四排是评价（GD&T）。没拍到的工具栏在 View → Toolbars 里打开。

## 顶部下拉框（Settings）
照片顶部 STARTUP、A2、PORT 5 1.5X130MM (M2)、T1A0B0、XPLUS、Workplane 这一排。选了只是往程序里插一行，执行才生效。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| STARTUP 视图 | 调回保存过的图形视图 | 报告截图、看图 |
| A2 坐标系 | 调回保存过的坐标系 | 建系后复用、重跑模板 |
| PORT 5…(M2) 测头 | 选测头，插入 LOADPROBE 行 | 校准前先对针；Alt+F3 搜 LOADPROBE 查程序有几个针 |
| T1A0B0 测尖角度 | 选角度，插入 TIP 行 | 执行 TIP 行测座才转；转完再采原点 |
| XPLUS 工作面 | 选当前工作面方向 | 评价距离/角度时选错面结果就错 |

## Graphic View 视图（第一排立方体）
只管右边图形窗口怎么看，不动机器、不改数据。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| X+ / X- / Y+ / Y- / Z+ / Z- | 从六个方向正着看工件 | 找图、对位、看孔朝向 |
| 等轴测 Isometric | 斜着看立体图 | 看整体、报告截图 |
| 按测头方向看 | 沿当前测尖方向看工件 | 换角度后确认针朝哪 |
| 实体/线框 Solid | 实体和线框切换 | 线框看内部孔，实体看外形 |
| 曲面边 Surface Edges | 描粗曲面边缘 | 数模上选面选边 |
| 透明 Transparency | 数模变透明 | 看内部特征 |
| 3D 网格 Grid | 显示/隐藏网格 | 看位置参考 |

## Graphic Modes 图形模式（第二排）
管图形窗口的操作方式和显示。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| View Setup 视图设置 | 分屏、三视图、方向设置 | 右边三视图找图 |
| Save/Create Views 保存视图 | 存当前视图以后调回 | 报告固定角度截图 |
| Snapshot 快照（相机） | 插入 SNAPSHOT 行 | 执行后截图进报告；工件摆放照片 |
| Scale to Fit 适合窗口 | 图缩放到满屏，Ctrl+Z | 图不见了先点它 |
| Draw Surfaces 画曲面 | 开关实体曲面显示 | 选面采点 |
| Repaint 重绘 | 刷新图形 | 图花了、没刷新时点 |
| Center Probe 测头居中 | 动画时测头始终在中间 | 跟看程序路径 |
| Curve/Surface 曲线/曲面模式 | 线框选曲线、实体选曲面 | 自动特征点选数模 |
| Translate 平移 | 拖动平移图形 | 找图 |
| 2D/3D Rotate 旋转 | 平面/立体旋转图形 | 看工件各面 |
| Program Mode 编程模式 | 在图形上点选编程序 | 自动特征、QuickFeature |
| Text Box 文本框 | 挪特征标签、公差框 | 报告排版、DimInfo |
| Quick Fixture 快速夹具 | 拖动夹具和工件模型 | 离线编程防撞 |
| GD&T Selection 选公差 | 框选数模/图纸上的形位公差导入 | 评价、FCF |
| CAD Lighting 光照 | 数模光照透明设置 | 看图 |
| Display Symbols 符号 | 点/特征符号样式大小 | 看采点位置 |
| Clipping Planes 剖切 | 剖开数模看截面 | 看内部孔、壁厚 |

## Probe Mode 测头模式（人头像/箭头）
决定机器听谁的：人还是程序。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| Manual 手动（人头像）Alt+X | 操纵盒采点，插入 MODE/MANUAL | 建系采原点、手动平面 |
| DCC 自动（箭头）Alt+Z | 机器按程序跑，插入 MODE/DCC | 转角度、自动特征、正式测量 |
| Take Hit 采一点 | 手动模式记一个点 | 采点 |
| Erase Hit 删点 | 删最近一个点 | 采错重采 |
| Probe Readouts 读数窗 | 看当前坐标读数 | 对原点、找位置 |
| Find Nominals 找理论值 | 采点自动对数模理论值 | 有数模时采点 |
| Point Only 只采点 | 只记点不拟合特征 | 特殊采点 |

## Measured 手动特征
先点图标告诉软件要采什么，再用操纵盒采点。建系主要用这排。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| Point 点 | 采一个点 | 定原点 |
| Line 线 | 至少2点拟合线 | 拉直方向 |
| Plane 面 | 至少3点拟合面 | 定 Z 方向、基准面 |
| Circle 圆 | 至少3点拟合圆 | 孔/圆柱定心 |
| Round/Square Slot 圆槽/方槽 | 采槽 | 槽定位 |
| Cylinder 圆柱 / Cone 圆锥 / Sphere 球 / Torus 圆环 | 多层采点拟合 | 轴、球心基准 |
| Set 特征集 | 一组特征打包 | 阵列孔评价 |
| Guess 猜测 | 按点数自动猜特征类型 | 不确定时用，猜错点图标纠正 |

## Auto Features 自动特征（第三排）
点图标开对话框，在数模上点特征或填理论值，Create 插入程序，DCC 执行时机器自己采。照片里 CIR7 就是自动圆。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| Vector Point 矢量点 | 带方向的单点 | 曲面点、厚度 |
| Surface Point 曲面点 | 曲面上一点 | 轮廓检查 |
| Edge Point 边点 / Angle Point 角点 / Corner Point 拐点 | 边、角、拐角点 | 边距、倒角 |
| High Point 最高点 | 面上最高处 | 平面度辅助 |
| Line 线 / Plane 面 | 自动采线/面 | 基准、评价 |
| Circle 圆 | 自动采圆，设点数/深度 | 孔径、位置度 |
| Ellipse 椭圆 / Polygon 多边形 | 椭圆、多边形 | 特殊孔 |
| Round/Square/Notch Slot 槽 | 圆槽/方槽/缺口槽 | 槽宽位置 |
| Cylinder 圆柱 / Cone 圆锥 / Sphere 球 | 自动采立体特征 | 轴线、同轴度 |
| Flush and Gap 面差间隙 | 两件高低差（激光） | 钣金装配 |
| Profile 2D / Blob | 二维轮廓（影像） | 影像机用 |

## Constructed 构造特征
不用采点，用已有特征算出新特征。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| 构造点 | 交点、中点、投影点 | 原点、中心 |
| 构造线 | 拟合线、交线、中线 | 方向、距离评价 |
| 构造面 | 拟合面、中间面、基准面 | 建系、平行度 |
| 构造圆 | 拟合圆、交圆、孔阵列中心圆 | 阵列中心、位置度 |
| 构造槽/圆柱/圆锥 | 由已有特征算 | 评价 |

## Alignment 坐标系
面定方向、线拉直、点定原点。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| QuickAlign 快速建系 | 选好特征一键建系 | 3-2-1 建系 |
| New Alignment 新建 | 开坐标系对话框 Insert→Alignment→New | 正式建系 |
| Save Alignment 保存 | 存坐标系文件 | 下次复用 |
| Recall Alignment 调回 | 调回存过的坐标系 | 重跑模板 |
| Equate Alignment 等同 | 工件挪动后找回坐标系 | 工件被碰后恢复 |

## ClearanceCube / 安全距离
防撞。安全平面 Clearance Planes 在 Insert→Parameter Change 里设，记得全部自动添加。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| ClearanceCube 安全立方体 | 在工件外设安全盒，横移走盒外 | 自动特征之间防撞 |
| Show Clearance Plane/Cube | 显示安全面/安全盒 | 检查高度够不够 |
| Path Lines 路径线 | 显示针头走的路线 | 跑前查撞机 |
| Regenerate/Optimize Path | 重算/优化路径顺序 | 改程序后 |
| Animate Path 动画 | 动画演示采点过程 | 离线检查 |
| Quick Path 快速路径 | 自动加避让移动 | QuickFeature 编程 |
| Auto Wrist 自动转头 | 自动选测头角度 | 多角度自动特征 |

## Dimension 评价（第四排 GD&T 符号）
特征测完才评价。先选特征，再点图标填公差，Create。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| Location 位置 / Distance 距离（↔） | 坐标位置、两特征距离 | 两条线距离就是这个 |
| Angle Between 角度（∠） | 两特征夹角 | 角度检查 |
| Position 位置度（⌖） | 孔位置偏多少 | 最常用 |
| Flatness 平面度（▱）/ Straightness 直线度（—） | 面/线平不平直不直 | 基准面检查 |
| Circularity 圆度（○）/ Cylindricity 圆柱度（⌭） | 圆/圆柱形状 | 孔、轴 |
| Perpendicularity 垂直度（⊥）/ Parallelism 平行度（∥） | 两特征角度关系 | 面、轴 |
| Concentricity 同心度（◎）/ Coaxiality 同轴度 | 中心对不对齐 | 孔轴 |
| Runout 跳动（↗）/ Total Runout 全跳动 | 旋转跳动 | 轴类 |
| Profile 轮廓度（⌒/⌓） | 线/面轮廓偏差 | 曲面件 |
| Angularity 倾斜度 / Symmetry 对称度 / Size 尺寸 / Keyin 手输 | 倾斜、对称、尺寸、手工录入 | 按图纸选 |

## Edit Window 程序窗口
管程序行：标记、执行、改。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| Execute 执行（▶）Ctrl+E | 跑标记的特征 | 正式测量 |
| Mark Current/All/Clear 标记 | 标一行/全选/清标记，F3 标一行 | 跳步重测、重跑模板全选 |
| Breakpoint 断点 | 程序停在这里 | 调试 |
| Summary/Command/DMIS 模式 | 摘要/命令/DMIS 显示 | 看程序、改参数用 Command |
| Cut/Copy/Paste/Undo | 剪切复制粘贴撤销 | 改程序、阵列 Pattern |
| Print 打印 | 打程序/报告 | 存档 |
| Comment 注释（短信图标） | 插入注释/照片 | 工件摆放照片、操作提示 |
| Status/Report Window | 状态窗/报告窗 | 看结果、出报告 |

## File Operations 文件
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| New/Open/Save/Save As | 新建/打开/保存/另存程序 | 开工先存一份 |
| Close/Quit | 关程序/退出 | 收尾 |

## Graphic Items 显示开关
右边图上什么显示什么不显示，找不到东西先查这排是不是关了。
| 图标 | 干什么 | 和什么联动 |
|---|---|---|
| Show CAD / GD&T / Notes | 显示数模、数模公差、注释 | 选特征、评价 |
| Feature Label IDs | 显示特征名标签 | 找特征 |
| Show Probe/Machine/Fixture | 显示测头/机器/夹具模型 | 离线看路径 |
| Show Clearance Plane/Cube | 显示安全面/盒 | 防撞检查 |
| Rotation Widget 旋转小方块 | 左下角点面转视图 | 快速转正视图 |
