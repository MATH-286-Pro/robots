# UMI 夹爪的视觉定位标记

`umi_gripper.asset.yaml` 加载 `umi_gripper.xml`。初始指尖朝 +X，+Z 向上。从上方观察并让指尖指向画面上方时，左侧为 +Y。下表为 OpenCV `DICT_4X4_50` 识别结果，黑框尺寸按原图像素比例换算。

| 手指 | ID | 黑框宽 × 高（mm） | 备份中的源图 | 黑色网格 |
| --- | --- | --- | --- | --- |
| 左 | 0 | 15.921 × 15.921 | `left_aruco_sticker.png` | `meshes/aruco_left.stl` |
| 右 | 1 | 15.576 × 15.558 | `right_aruco_sticker.png` | `meshes/aruco_right.stl` |

两个标记共用 `meshes/aruco_white.stl`，尺寸为 18 × 18 × 0.02 mm。估算位姿时使用黑框外边长，白色留边不计入码长。运行时只加载标记网格和纯色材质，无需贴图目录。

按各自的黑框外接矩形等分六行六列，保留原图偏移。对角相接处倒角 0.005 mm，黑面高出白底 0.05 mm，均为渲染用的工程近似。两层随各自手指座移动，无质量、无碰撞。

## 源文件与重建

原始贴图版位于外置盘 `Robotics/` 下的 `backups/robot_description-before-mjcf-20261231-143038-BNfJF7/umi_gripper/`。该备份包含原生 XML 和 `textures/` 下的两张源图。重建时从备份复制完整的旧版模型到临时迁移输入目录，由 Photon 的 `scripts/migrate_mjcf.py` 调用 `scripts/umi_markers.py` 生成网格。迁移时使用临时目录中的旧版结构。交付时将生成的 XML 所引用的 9 个 STL 直接放入空的 `meshes/`，把编译器设为 `meshdir="meshes"`。同名网格以 MJCF 引用的版本为准。旧 URDF 网格和源图留在备份中。

## 识别验证

用 MuJoCo 渲染每指位移 0、21.25、42.5 mm 的俯视、斜视和远景（960 × 720）以及 gripper_gopro（1920 × 1080）。OpenCV 在 12 帧中识别出全部 24 个标记。验证范围为仿真，未标定实物印刷尺寸或真实相机。
