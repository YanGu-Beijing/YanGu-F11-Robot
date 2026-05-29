# F11 Robot（Yangu 机器狗）

F11 Robot 是一款四足机器狗（Quadruped Robot）开源项目。本仓库包含从机械设计、PCB 制造到 ROS 仿真所需的完整资料，可用于自行加工、装配与仿真验证。

## 项目概览

| 项目 | 说明 |
|------|------|
| 机器人类型 | 四足机器狗 |
| ROS 包名 | `yangu` |
| 自由度 | 12 个主驱动关节（每条腿 3 个：hip / thigh / calf） |
| 传感器 | 激光雷达、摄像机（见制造图纸） |
| 文件格式 | STEP / IGS（机械）、Gerber（PCB）、URDF / STL（仿真） |

## 目录结构

```
F11Robot/
├── 01 F11 Robot Documents/          # 装配文档与零部件清单
├── 02 F11 Robot URDF/               # ROS URDF 仿真包
├── 03 F11 Robot PCB Documents/      # 电源板 PCB 制造文件
├── 04 F11 Robot Manufacturing Drawings/  # 机械加工图纸（STEP/IGS）
└── 05 F11 Robot Demo Videos/        # 演示视频
```

### 01 F11 Robot Documents

| 文件 | 说明 |
|------|------|
| `机器狗装配指导.pdf` | 机器狗整机装配指导手册 |
| `F11机器狗零部件开源清单.xlsx` | 零部件 BOM 与开源清单 |

### 02 F11 Robot URDF

ROS Catkin 功能包，由 SolidWorks URDF Exporter 导出，路径为 `urdf/yangu/`。

```
urdf/yangu/
├── urdf/yangu.urdf          # 机器人运动学模型
├── meshes/                  # STL 网格文件（各连杆与电机转子）
├── config/joint_names_yangu.yaml  # 控制器关节名称配置
├── launch/
│   ├── display.launch       # RViz 可视化
│   └── gazebo.launch        # Gazebo 仿真
├── package.xml
└── CMakeLists.txt
```

**关节命名规则**（四条腿 × 三关节）：

| 腿 | 前缀 | 关节 |
|----|------|------|
| 左前 | `fl_` | `fl_hip_joint`, `fl_thigh_joint`, `fl_calf_joint` |
| 右前 | `fr_` | `fr_hip_joint`, `fr_thigh_joint`, `fr_calf_joint` |
| 左后 | `rl_` | `rl_hip_joint`, `rl_thigh_joint`, `rl_calf_joint` |
| 右后 | `rr_` | `rr_hip_joint`, `rr_thigh_joint`, `rr_calf_joint` |

URDF 中还包含各关节对应的 `*_rotor_joint` 及 `*_foot_joint`，用于电机转子与足端可视化。

### 03 F11 Robot PCB Documents

电源板（Power PCB）制造资料，版本日期 **2026-01-08**。

| 文件/目录 | 说明 |
|-----------|------|
| `power_PCB1_20260108/` | Gerber 层文件、钻孔文件及飞针测试配置 |
| `BOM_Board1_PCB1_2026-01-08.pdf` | 元器件 BOM 清单 |

PCB 下单说明参见目录内 `PCB下单必读.txt`，或参考 [嘉立创 PCB 下单文档](https://prodocs.lceda.cn/cn/pcb/order-order-pcb/index.html)。

### 04 F11 Robot Manufacturing Drawings

约 100 个机械零件的 STEP / IGS 三维模型，涵盖：

- **整机**：`机器狗总装配图.IGS`
- **机身结构**：上下外壳、骨架支撑梁、加强板、背板等
- **腿部机构**：大腿/小腿骨架、连杆、销轴、脚尖、关节模组（120 系列）
- **电气舱**：电气固定板、电源板-PCB、电脑固定件、锁线板、风扇盖板等
- **感知模块**：激光雷达、摄像机、雷达托板、遮光罩、防护罩

可使用 SolidWorks、Fusion 360、FreeCAD 等 CAD 软件打开 STEP / IGS 文件。

### 05 F11 Robot Demo Videos

| 文件 | 说明 |
|------|------|
| `F11 Robot.mp4` | 机器狗演示视频 |

## 快速开始：ROS 仿真

### 环境要求

- ROS（Melodic / Noetic 或兼容版本）
- 依赖包：`roslaunch`, `robot_state_publisher`, `rviz`, `joint_state_publisher_gui`, `gazebo`

### 安装与运行

```bash
# 1. 将 yangu 包复制到 catkin 工作空间
cp -r "02 F11 Robot URDF/urdf/yangu" ~/catkin_ws/src/

# 2. 编译
cd ~/catkin_ws
catkin_make
source devel/setup.bash

# 3. RViz 可视化（带关节滑块控制）
roslaunch yangu display.launch

# 4. Gazebo 仿真
roslaunch yangu gazebo.launch
```

## 装配与制造流程建议

1. 查阅 `01 F11 Robot Documents/F11机器狗零部件开源清单.xlsx` 确认所需零部件
2. 使用 `04 F11 Robot Manufacturing Drawings/` 中的 STEP 文件进行 CNC 加工或 3D 打印
3. 按 `03 F11 Robot PCB Documents/` 下单制造电源板并焊接元器件
4. 参照 `机器狗装配指导.pdf` 完成整机装配
5. 使用 URDF 包在 RViz / Gazebo 中验证运动学模型

## 许可证

URDF 功能包声明为 **BSD** 许可证（见 `package.xml`）。机械图纸与 PCB 文件的使用条款请以项目发布方的开源协议为准。
