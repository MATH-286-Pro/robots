# Photon 机器人模型 v3

每个模型使用同目录的 `<id>.asset.yaml` 和 `<id>.xml`。用 `load_asset(path=...)` 读取清单，例如 `specialist_handheld/specialist_handheld_dual.asset.yaml`。文件名前缀与清单 id 和 MJCF model 一致。Specialist 两种手持夹爪都使用 `_dual` 作为双手模型入口，保留原生驱动与联动约束。

GenRobot 手持夹爪按 CAD 截面拆分为五个底座凸包和每指四个凸包。Specialist 机器人保留原生 XML 的三块底座碰撞盒和自碰撞排除配置，底座与手指仍有几何重叠。可运行 `scripts/isaaclab31.sh -m unittest tests.test_mjcf` 检查 GenRobot 行程和 Specialist 底座尺寸。Specialist 原生版保留源模型的接触配置。质量为 1e-9 kg 的固定跟踪帧使用 1e-13 kg·m² 的正对角惯量，避免 Newton 自动替换零惯量。

## Boston Dynamics Spot 带臂版

使用 [spot_arm/spot_arm.asset.yaml](spot_arm/spot_arm.asset.yaml) 加载机器人。模型保留浮动基座和 19 个驱动器，其中四足 12 个、机械臂 6 个、夹爪 1 个。选择 `home` 关键帧可恢复站立收臂姿态。地面和其他场景元素由使用方提供。

模型来源和 BSD-3-Clause 许可见 [list.md](list.md#license-for-spot_arm)。

## 千觉 Xense XTac-UMI G1

手持版提供左右单手和双手入口，执行版每个入口对应一只夹爪。下表中的 ID 同时是 XML 和 `.asset.yaml` 的文件名前缀。左右手由 ID 区分，单爪内部使用相同的跟踪帧名。

| 目录 | 裸爪或手持版 ID | 带 12 mm 法兰转接件 |
| --- | --- | --- |
| [手持版](gripper_xense_handheld/) | `xense_handheld_left`、`xense_handheld_right`、`xense_handheld_dual` | 无 |
| [RS00 执行版](gripper_xense_robot_rs00/) | `xense_robot_rs00_left`、`xense_robot_rs00_right` | 各 ID 追加 `_with_mount` |
| [EL05 执行版](gripper_xense_robot_el05/) | `xense_robot_el05`（左右通用） | ID 追加 `_with_mount` |

模型基于千觉原生 MJCF，外观网格保持原样。零位整体绕世界 +Y 旋转 90°，位置从官方的 (x, y, z) 转为 (z, y, −x)。官方 link 保留局部工具轴 +Z，Photon 跟踪帧以 +X 朝指尖、+Y 朝左指、+Z 朝上。执行版保留 XML 根旋转，手持版把同一旋转放在球关节所在的夹爪基座上。跟踪帧固定在各自的基座上。

- `tracking_link_tcp` 取官方 EEF 的闭合指尖中心。裸爪零位 TCP 坐标（mm）为手持版 (189.422, 0, −36.575)、RS00 (209.258, 0, −34.850)、EL05 (200.922, 0, −36.575)。手持版的 follower 原点位于基座后方 11.5 mm。以 follower 对齐裸爪基座时，RS00 的 TCP 相对手持版偏移 (+8.336, 0, +1.725) mm，跨型号复用轨迹时按 TCP 对齐。
- `tracking_link_camera0` 取官方 `*_camera_optical_link` 的镜窗顶点，光轴为跟踪帧 +X。原光学帧仍使用 +Z 前、+X 右、+Y 下。
- 左右手的 `tracking_link_teleop` 均为 `tracking_link_tcp` 的固定子坐标系，轴向一致，暂定偏移为 (−100, 0, −10) mm。读取原生 SDK 外参时使用官方 `*_tracker_link` 的姿态。

手持版采用单个固定 `base_link`。每只手有三个平移滑轨和一个四元数球关节，零位指尖沿世界 +X。单手保留 `left_base_link` 或 `right_base_link` 以及 `gripper` 指驱动。双手在 (0, ±0.2, 0.3) m 安装，跟踪帧和驱动名分别加 `l_`、`r_`。单手球关节名为 `ball`，双手为 `l_ball`、`r_ball`。独立 XML 的旋转驱动量为球关节旋转向量在 gear 方向的分量。Photon 用六轴 site 阻抗执行器控制每侧基座。双指保留手持版 URDF 铰链和联动，`open` 关键帧对应全开，每指 0.504749 rad。伺服参数沿用 EL05 近似值，限幅 ±1 N·m。

[厂家 XTac UMI G1 参数](https://xenserobotics.com/product/392226/detail/22) 标称手持主夹爪约 370 g，即每只 0.370 kg。手持版没有完整惯量实测数据。仿真将 EL05 基座和双指的 0.153、0.140、0.140 kg 及惯量矩阵按 0.370 / 0.433 等比例缩放，质心沿用各自局部估计。另有每轴 1 g 的虚拟滑轨，单手运动质量合计 0.373 kg。从闭合位姿的外观网格分段拟合凸包，手指内外侧用直边截面，每根手指的指腹和指尖共用一个凸包（20 顶点、36 三角面），掌部与相机外壳共用一个凸包，后侧以斜面连接，镜头使用 MJCF 原生球体，半径约 16.62 mm，露出掌部 8.5 mm。PICO 跟踪器和指根内部转轴无独立碰撞体，掌部斜面覆盖部分跟踪器底部空间。每手 10 件，掌部（含相机外壳）和镜头各 1 件，每指的外壳、指节、指杆、含指尖的指腹共 4 件。每个凸包至多 32 顶点和 60 三角面，单手与双手共用对应的局部 `meshes/{left,right}/*_collision.stl`。指尖闭合间隙约 0.1 mm。原始外观 STL 未变。该模型未标定真实触觉和夹持力。

RS00 和 EL05 执行版（含安装座）沿用手持版的分段碰撞体。掌部和相机外壳合为 16 顶点凸包，镜头用半径约 16.62 mm 的球体，最前端与相机光学原点对齐。每指 4 块，指腹与指尖共用 20 顶点凸包。按各机型的 TCP 和转轴定位，RS00 指根下方按其较浅的外壳裁平。101 个开合位置的最小指尖间隙约 0.1 mm。电机主体使用局部 X 轴圆柱。EL05 直径 46 mm、长 44 mm，侧壳用 1 个方盒。RS00 直径 57 mm、长 51 mm，侧壳、接头和两处出线合为 1 个长方体，按左右版本分别定位。电机与手指的采样最小间隙分别约 8.74 mm 和 3.18 mm。两款均为 12 件，可选安装座各增加 1 件原法兰碰撞体。

执行版保留官方驱动、传感器、惯量和接触排除。左指轴反向并同步调整限位和等式约束，两指关节量相等，0 为闭合，最大开度为每指 0.504749 rad，`gripper` 控制右指。

## 跟踪坐标系

固定跟踪坐标系直接按 body 名从模型读取。G1 保留原生浮动基座与驱动器，支持相机、IMU、雷达和手掌等坐标系。Specialist 手持版在 TCP 下保留 teleop_tracking_link。VX300S 支持 vx300s/ 前缀坐标系和原生 link 名。UMI 使用原生驱动模型 `umi_gripper/umi_gripper.asset.yaml`，保留 TCP 和 gripper_gopro 相机。零位时指尖朝 +X，左指沿 +Y 张开，右指沿 −Y 张开。根部六个控制轴在零位与世界 XYZ 对齐。带被动指关节的版本已移至库外备份。Photon 遥操作使用 `specialist_handheld_dual`。OBJ 版保留各自的 TCP 和腕部相机坐标系，没有独立的 teleop_tracking_link。

## 旧 URDF 源库说明

# Instructions

## Other Open Source Robot Description Repo
- [Google Deepmind XML files](https://github.com/google-deepmind/mujoco_menagerie/tree/main)

## Check URDF mass and inertia

Enable the pre-commit hook once per clone with `git config --local core.hooksPath .githooks`.
This setting applies to this repository only. If you already use a custom hook directory,
call `python3 scripts/check_urdf.py --staged` from your existing pre-commit hook instead.

- `python3 scripts/check_urdf.py` checks working files, including untracked, non-ignored URDFs.
- `python3 scripts/check_urdf.py --staged` checks every URDF in the Git index, exactly as it will
  be committed. After fixing an error, stage the corrected file and retry the commit.

The checker requires Python 3.8+ and Git. Every link, including fixed frames, must have one
`inertial` element with a finite positive mass and all six finite inertia components.
The inertia matrix must be positive definite and its principal moments must satisfy the
triangle inequalities. Zero off-diagonal entries are valid.

## Rules when creating .urdf
> **Physics**  
> DO NOT USE ZERO MASS OR ZERO INERTIA LINK  
> otherwise IsaacSim wil automaticlly add some mass and inertia when importing the .urdf files  

> **Joint**  
> Use dont_collapse="true" if you have fixed joint  
> Otherwise the fixed child link will become a sub-tree of parent link in **IsaacSim**    
```xml
  <joint name="joint1" type="fixed" dont_collapse="true">
    <axis xyz="1 0 0"/>
    <origin rpy="0 0 0" xyz="0 0 0"/>
    <parent link="link1"/>
    <child link="link2"/>
  </joint>
```

> **Material**  
> If you want you link to preserve coclor when imported to **IsaacSim**  
> Define the material color at the beginning of the .urdf file  
> Instead of define the material color in the link
```xml
# use this
  <material name="orange">
    <color rgba="1 0.27 0.0 1" />
  </material>

  <link name="vx300s_left_finger_link">
    <visual>
      <material name="orange"/>
    </visual>
  </link>

# instead of this
  <link name="vx300s_left_finger_link">
    <visual>
      <material name="orange">
        <color rgba="1.0 0.27 0.0 1.0"/>
      </material>
    </visual>
  </link>
```