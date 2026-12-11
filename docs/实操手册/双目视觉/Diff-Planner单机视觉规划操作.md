# Diff\-Planner单机视觉规划操作

介绍在香橙派（Orange Pi）机载电脑上基于 Diff\-Planner 完成单机视觉规划的完整操作流程，以 0 号机为例。

整体分四步：先在终端 A 运行 run\_single\_vio\.sh 一键启动定位与规划，看到 WAIT\_TARGET 后保持终端运行；确认定位稳定、px4ctrl 就绪且场地允许起飞后，在终端 B 执行起飞脚本并悬停；随后在 RViz 中 用 3D Nav Goal 选取三维目标点，手动模式下 /goal 直接触发规划；任务结束执行降落脚本，确认落地且飞控上锁后再关闭终端。

<div style="background-color: #fff3e6; border: 1.5px solid #ffb366; border-radius: 14px; padding: 14px; display: flex; align-items: flex-start; gap:10px;">
  <span style="font-size:18px;">💡</span>
  <div style="font-size:15px; color:#222; line-height:1.6;">
    <strong>操作提醒：</strong>登录香橙派后先选择 Noetic（2）环境。起飞前必须确认定位稳定、px4ctrl 已就绪且场地允许起飞；手动模式下 /goal 直接触发规划，无需运行 pub_trigger.sh。
  </div>
</div>

# 操作流程

本手册按照"启动定位规划 → 起飞悬停 → RViz 给目标点 → 降落结束"的顺序展开，步骤如下：

|序号|步骤|主要内容|
|---|---|---|
|1|启动定位和规划|运行 run\_single\_vio\.sh，看到 WAIT\_TARGET 后保持运行|
|2|起飞并悬停|确认定位稳定、px4ctrl 就绪，执行 takeoff\.sh|
|3|在 RViz 中给目标点|用 3D Nav Goal 选三维目标，/goal 触发规划|
|4|降落并结束|执行 land\.sh，确认落地、飞控上锁后关闭终端|

# 一、启动定位和规划

在**终端 A** 依次执行以下命令，进入工程目录、设置本机编号为 0，然后运行单机视觉规划脚本。看到终端持续打印 WAIT\_TARGET 后，保持终端运行。

```bash
cd ~/Diff-Planner
source devel/setup.bash
export DRONE_ID=0
./sh_files/run_single_vio.sh
```
<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉规划/img-01.png" width="950">
    <figcaption>终端 A 运行 run_single_vio.sh 后，FSM 持续输出 WAIT_TARGET，等待目标点触发</figcaption>
</figure>

run\_single\_vio\.sh 脚本内部按顺序完成串口权限、mavcmd 提速与各 launch 启动。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉规划/img-02.png" width="950">
    <figcaption>run_single_vio.sh 脚本内容：串口权限、mavcmd 提速与各 launch 的启动顺序</figcaption>
</figure>

脚本中各 launch 的作用如下：

|launch|作用|
|---|---|
|px4\.launch|MAVROS 连接 PX4 飞控，向 ROS 提供飞控状态和 IMU 数据|
|rs\_camera\.launch|启动 RealSense 相机，发布左右红外图和深度图|
|minicore\.launch|启动 VINS，融合双目图像与 IMU，输出机体位姿和速度|
|run\_exp\_single\_vio\.launch|启动规划器和轨迹服务器，用深度图和位姿建图，并将规划轨迹采样为位置指令|
|run\_ctrl\_vio\.launch|启动 px4ctrl，根据 VINS 里程计和位置指令计算控制量，并通过 MAVROS 发给飞控|
|multipointplan\_exp\_vio\.launch|可选的多航点任务，按配置依次发送目标点|
|exp\_rviz\.launch|打开实验用 RViz 配置，用于查看地图、轨迹和选取三维目标|

# 二、起飞并悬停

确认定位稳定、px4ctrl 已就绪且场地允许起飞后，将遥控器SB调整为自主飞行模式、SE保持弹出、SC调整为解锁模式，在**终端 B **执行起飞脚本，飞机自动起飞并悬停。

```bash
cd ~/Diff-Planner
source devel/setup.bash
./sh_files/takeoff.sh
```

# 三、在 RViz 中给目标点

稳定悬停后，在 RViz 工具栏选择 **3D Nav Goal**：按住左键选取水平位置，同时按住右键上下拖动调整高度，松开鼠标即发送目标点。手动模式下 /goal 直接触发规划，无需运行 pub\_trigger\.sh。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉规划/img-03.jpeg" width="950">
    <figcaption>RViz 中用 3D Nav Goal 选取三维目标点，红色为自动规划路径，绕开彩色体素障碍</figcaption>
</figure>

# 四、降落并结束

任务结束后，在终端 B 执行降落脚本。确认飞机落地后，将SC调整为上锁模式，再回到终端 A 按 Ctrl\+C 结束全部节点。

```bash
./sh_files/land.sh
```

# 五、操作视频

<p >
  <video width="950" controls>
    <source src="https://diffrobots.oss-cn-hangzhou.aliyuncs.com/nju-wiki/%E5%8F%8C%E7%9B%AE%E8%A7%86%E8%A7%89/%E8%A7%86%E8%A7%89%E8%A7%84%E5%88%92.mp4" type="video/mp4">
  </video>
</p>



