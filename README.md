# Photon 机器人模型 v3

每个模型使用同目录的 `<id>.asset.yaml` 和 `<id>.xml`。用 `load_asset(path=...)` 读取清单，例如 `specialist_handheld/specialist_handheld_dual.asset.yaml`。文件名前缀与清单 id 和 MJCF model 一致。Specialist 两种手持夹爪都使用 `_dual` 作为双手模型入口，保留原生驱动与联动约束。

GenRobot 手持夹爪按 CAD 截面拆分为五个底座凸包和每指四个凸包。Specialist 机器人保留原生 XML 的三块底座碰撞盒和自碰撞排除配置，底座与手指仍有几何重叠。可运行 `scripts/isaaclab31.sh -m unittest tests.test_mjcf` 检查 GenRobot 行程和 Specialist 底座尺寸。Specialist 原生版保留源模型的接触配置。质量为 1e-9 kg 的固定跟踪帧使用 1e-13 kg·m² 的正对角惯量，避免 Newton 自动替换零惯量。

## Boston Dynamics Spot 带臂版

使用 [spot_arm/spot_arm.asset.yaml](spot_arm/spot_arm.asset.yaml) 加载机器人。模型保留浮动基座和 19 个驱动器，其中四足 12 个、机械臂 6 个、夹爪 1 个。选择 `home` 关键帧可恢复站立收臂姿态。地面和其他场景元素由使用方提供。

模型来源和 BSD-3-Clause 许可见 [list.md](list.md#license-for-spot_arm)。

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