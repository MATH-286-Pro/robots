# Specialist 手持夹爪的 Insta360 X3 鱼眼参数

同目录的 `specialist_fisheye.json` 保存了单镜头 **2880 × 2880 像素、30 fps** 下的参数。数据来自 Specialist 公开的一台 X3 的出厂标定样例。真机对齐时，请从各自的原始 `.insv` 文件读取 `Default.Metadata.offset_v3`。

`front` 和 `rear` 是同一台相机的两个镜头。双手模型的 `l_wrist_camera_tracking_link` 和 `r_wrist_camera_tracking_link` 分别代表左右手的相机挂载坐标系。每只手都可以使用前后两个镜头。此文件不定义镜头相对挂载点的外参。

| 参数 | front | rear |
|---|---:|---:|
| fx (px) | 2238.121 | 2238.871 |
| fy (px) | 2237.216 | 2239.060 |
| cx (px) | 1436.424 | 1441.877 |
| cy (px) | 1449.131 | 1446.610 |
| xi | 1.94817 | 1.94817 |
| k1 | 0.39252487 | 0.39135978 |
| k2 | 1.23661351 | 1.2525574 |
| k3 | -3.86204076 | -3.91095424 |
| p1 | -0.00001075 | -0.00138846 |
| p2 | -0.00215951 | -0.00263395 |

上表中像素值保留三位小数。仿真时读取 JSON 中的完整精度。

## 部署与策略输入

| 用途 | 单镜头尺寸 | 帧率与延迟 |
|---|---|---|
| X3 后镜头 USB 实时流 | 720 × 720 | 30 fps，帧间隔约 33.3 ms。驱动实测从拍摄到显示的延迟中位数约 155 ms |
| 策略图像 | 360 × 360 | 将 720 图像每边缩小一半，沿用原帧时间戳。没有独立的相机延迟测量值 |

驱动估计相机内部处理耗时约 120–127 ms，已包含在上述 155 ms 测量中。仿真时按模拟环节选用一项，避免重复计入。30 fps 表示相机输出频率，策略推理和机器人控制可以有各自的频率。JSON 的 `deployment` 字段记录这些规格。

## 缩放后的内参（像素）

| 分辨率 | 镜头 | fx | fy | cx | cy |
|---|---|---:|---:|---:|---:|
| 720 × 720 | front | 559.530242 | 559.304032 | 359.106048 | 362.282661 |
| 720 × 720 | rear | 559.717742 | 559.764919 | 360.469355 | 361.652419 |
| 360 × 360 | front | 279.765121 | 279.652016 | 179.553024 | 181.141331 |
| 360 × 360 | rear | 279.858871 | 279.882460 | 180.234677 | 180.826210 |

以上数值按同一台 X3 的样例等比例换算，假设视场不变且没有裁剪。它们可用于仿真初值，尚未对 USB 实时画面做独立标定。以 360 后镜头为例，读取 `scaled_intrinsics["360x360"]["rear"]`，再从 `lenses["rear"]` 取 xi、k1、k2、k3、p1、p2。

## 在 Isaac Lab 和 MuJoCo 中复现

- 投影采用 MEI 全向模型。先用 xi 投影单位方向向量，再应用 Brown–Conrady 径向畸变 k1、k2、k3 和切向畸变 p1、p2。请按名称读取系数，避免当作 OpenCV fisheye 的四个系数。
- 原始标定使用 11904 × 5952 的双镜头坐标系。换算到单镜头时，前镜头 cx 保持原值，后镜头 cx 先减去 5952。随后将 fx、fy、cx、cy 都乘以 2880 / 5952。JSON 已完成这一步。
- 从 2880 等比例缩放到 720 或 360 时，分别将原始 fx、fy、cx、cy 除以 4 或 8，xi 和畸变系数保持不变。裁剪时还需扣除裁剪区域的左上角偏移。
- 可用官方 mei_project 对照仿真像素位置。镜头坐标系中的光轴方向 (0, 0, 1) 应落在 (cx, cy)。再对比离轴方向，检查边缘畸变。

## 官方来源

[拍摄规格](https://specialist-ai.github.io/) · [X3 标定样例](https://github.com/specialist-ai/specialist/blob/main/tests/fixtures/vi_ba/offset_v3_x3.json) · [投影、反投影及分辨率换算](https://github.com/specialist-ai/specialist/blob/main/packages/specialist_camera/src/specialist_camera/mei.py)

[USB 模式与延迟实测](https://github.com/specialist-ai/insta360_driver/blob/main/README.md) · [策略图像生成](https://github.com/specialist-ai/specialist#run) · [仿真采样](https://github.com/specialist-ai/specialist_sim#the-lenses)
