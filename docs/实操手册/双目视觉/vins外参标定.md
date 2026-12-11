# vins外参标定

介绍如何在 Diff\-Planner 工程中使用 VINS\-Fusion 完成相机到飞控 IMU 的外参标定。外参是左右目相机相对飞控 IMU 的位置与姿态变换，直接决定视觉定位的精度。

标定分三步：先把飞机放稳、标记起点与机头朝向，创建输出目录并启动 VINS；再用 rostopic 记下静止时的位置，手持飞机缓慢移动并按原朝向放回起点，逐轴比较前后坐标得到回位偏差；最后把本轮生成的两组 4×4 外参矩阵写回 VINS 配置文件，重新运行验证，可反复标定直到偏差满足要求。

<div style="background-color: #fff3e6; border: 1.5px solid #ffb366; border-radius: 14px; padding: 14px; display: flex; align-items: flex-start; gap:10px;">
  <span style="font-size:18px;">💡</span>
  <div style="font-size:15px; color:#222; line-height:1.6;">
    <strong>操作提醒：</strong>标定全程把飞机放稳、标记好起点和机头朝向；手持移动时动作要缓慢，途中可轻轻转动机身，放回时必须保持原机头朝向。读数稳定后再比较，差值单位为米。
  </div>
</div>


# 标定流程

本指南按照"启动 VINS → 移动检查回位偏差 → 写回外参配置"的顺序展开，步骤如下：

|序号|步骤|主要内容|
|---|---|---|
|1|创建输出目录并启动 VINS|放稳飞机、标记起点机头，创建 vins\_output 并运行 run\_vins\.sh|
|2|手持移动并检查回位偏差|记录静止位置，缓慢移动后原朝向放回，逐轴比较坐标偏差|
|3|将外参写回 VINS 配置|把两组 4×4 矩阵替换到 fast\_drone\_250\.yaml 并重跑验证|

# 一、创建输出目录并启动 VINS

将飞机放稳，标记起点和机头朝向。在**终端 A** 依次执行以下命令：进入工程目录、创建 vins\_output 输出目录、加载工作空间环境，然后运行 VINS 启动脚本。

```bash
cd ~/Diff-Planner
mkdir -p vins_output
source devel/setup.bash
./sh_files/run_vins.sh
```
<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/外参标定/img-01.png" width="950">
    <figcaption>终端 A：创建 vins_output 目录并运行 run_vins.sh，roslaunch 启动 VINS 相关节点</figcaption>
</figure>

# 二、手持移动并检查回位偏差

在**终端 B** 选择 Noetic 环境，执行 rostopic echo 命令订阅 VINS 融合位姿，先记下静止时 pose → pose → position 的 x、y、z 三个基准值。

```bash
rostopic echo /vins_fusion/imu_propagate
```

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/外参标定/img-02.jpeg" width="950">
    <figcaption>终端 B：rostopic echo /vins_fusion/imu_propagate，红框为静止时 position 的 x、y、z 基准值</figcaption>
</figure>

定位稳定后，拿起飞机缓慢移动，途中轻轻转动机身，再按原朝向放回起点。等读数稳定后，逐轴比较移动前后的坐标，差值即为该轴的回位偏差，单位为米。记录偏差后，在两个终端按 Ctrl\+C 结束本轮。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/外参标定/img-03.jpeg" width="950">
    <figcaption>移动并按原朝向放回起点后，红框为回位 position 读数，与静止基准值逐轴做差即偏差</figcaption>
</figure>

# 三、将本轮外参写回 VINS 配置

在 \~/Diff\-Planner 下打开 vins\_output/extrinsic\_parameter\.txt，里面包含两组完整的 4×4 矩阵，把它们分别替换到 VINS 配置文件 `/Diff-Planner/src/realflight_modules/VINS-Fusion/config/fast_drone_250.yaml` 的同名位置。

- **body\_T\_cam0：**左目相机到飞控 IMU 的变换；

- **body\_T\_cam1：**右目相机到飞控 IMU 的变换。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/外参标定/img-04.png" width="950">
    <figcaption>vins_output/extrinsic_parameter.txt：body_T_cam0 与 body_T_cam1 两组 4×4 外参矩阵</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/外参标定/img-05.jpeg" width="950">
    <figcaption>fast_drone_250.yaml：把两组矩阵替换到同名 body_T_cam0、body_T_cam1 位置（红框）</figcaption>
</figure>

每个矩阵左上角的 3×3 表示相机朝向，第四列前三项表示光心在 IMU 坐标系中的位置（米）。保存后重新运行脚本，沿相近路线移动并回位，可重复标定和比较，直到偏差满足要求。

# 四、操作视频

<p >
  <video width="950" controls>
    <source src="https://diffrobots.oss-cn-hangzhou.aliyuncs.com/nju-wiki/%E5%8F%8C%E7%9B%AE%E8%A7%86%E8%A7%89/Vins%E5%A4%96%E5%8F%82%E6%A0%87%E5%AE%9A.mp4" type="video/mp4">
  </video>
</p>



