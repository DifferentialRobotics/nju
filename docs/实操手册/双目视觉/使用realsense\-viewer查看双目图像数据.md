# 使用realsense\-viewer查看双目图像数据

介绍如何在香橙派（Orange Pi）图形桌面上使用 RealSense 官方工具 realsense\-viewer 查看双目相机的左右目图像与深度图。

先打开终端并选择 Noetic 环境，运行 realsense\-viewer 启动图形界面；再在 Stereo Module 中设置分辨率与帧率、勾选深度与左右红外流并打开开关；最后确认深度图、左目、右目三幅画面都在正常刷新，随后关闭 Viewer 释放相机，为后续 VINS 等视觉算法做好准备。

<div style="background-color: #fff3e6; border: 1.5px solid #ffb366; border-radius: 14px; padding: 14px; display: flex; align-items: flex-start; gap:10px;">
  <span style="font-size:18px;">💡</span>
  <div style="font-size:15px; color:#222; line-height:1.6;">
    <strong>操作提醒：</strong>确认两幅灰度（红外）图都在刷新后，务必关闭 Viewer 再进行后续操作。RealSense 相机同一时刻只能被一个进程占用，不关闭 Viewer 会导致相机节点无法打开设备。
  </div>
</div>


# 操作流程

本节按照"打开终端 → 启动 Viewer → 配置并打开数据流 → 确认画面后关闭"的顺序展开，步骤如下：

|序号|步骤|主要内容|
|---|---|---|
|1|打开终端并选择 Noetic|香橙派图形桌面打开终端，选择 Noetic（2）环境|
|2|运行 realsense\-viewer|执行命令启动 RealSense Viewer 图形界面|
|3|配置 Stereo Module|640×480、15 FPS，勾选 Depth、Infrared 1、Infrared 2 并打开开关|
|4|确认画面并关闭|确认深度图、左目、右目三幅画面刷新，关闭 Viewer 释放相机|

# 一、打开终端并选择 Noetic 环境

在香橙派图形桌面打开终端，终端会提示选择 ROS 环境，输入 2 选择 Noetic，进入命令行提示符。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉查看/img-01.png" width="950">
    <figcaption>香橙派图形桌面终端，提示选择环境，输入 2 选择 Noetic</figcaption>
</figure>

# 二、运行 realsense\-viewer

在终端中输入并执行 `realsense-viewer` 命令，启动 RealSense Viewer 图形界面。启动过程中终端可能打印 libGL、rockchip 相关的显卡驱动警告，这些不影响工具正常使用，无需处理。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉查看/img-02.png" width="950">
    <figcaption>终端执行 realsense-viewer 命令，libGL 为显卡驱动警告，不影响 Viewer 启动</figcaption>
</figure>

# 三、配置 Stereo Module 并打开数据流

在 RealSense Viewer 左侧展开 Stereo Module，进行如下设置：

- 分辨率选择 **640 × 480**，帧率选择 **15 FPS**；

- 勾选 **Depth（Z16）** 深度流、**Infrared 1（Y8）** 左红外流和 **Infrared 2（Y8）** 右红外流；

- 打开 Stereo Module 右上角的模块开关，开始传输数据。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉查看/img-03.jpeg" width="950">
    <figcaption>RealSense Viewer 界面：展开 Stereo Module，设置 640×480、15 FPS，勾选 Depth、Infrared 1、Infrared 2</figcaption>
</figure>

# 四、确认三幅画面并关闭 Viewer

打开开关后，界面从左到右依次显示三幅画面：

- **左侧 Depth stream：**深度图，以伪彩色表示每个像素的距离；

- **中间 Infrared 1：**左红外相机的灰度图像；

- **右侧 Infrared 2：**右红外相机的灰度图像。

确认三幅画面、尤其两幅红外灰度图都在持续刷新后，关闭 Viewer 释放相机。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/视觉查看/img-04.png" width="950">
    <figcaption>打开开关后从左到右依次为深度图、左目红外图、右目红外图，三幅画面均在刷新</figcaption>
</figure>

# 四、操作视频

<p >
  <video width="950" controls>
    <source src="https://diffrobots.oss-cn-hangzhou.aliyuncs.com/nju-wiki/%E5%8F%8C%E7%9B%AE%E8%A7%86%E8%A7%89/%E8%A7%86%E8%A7%89%E6%9F%A5%E7%9C%8B.mp4" type="video/mp4">
  </video>
</p>



