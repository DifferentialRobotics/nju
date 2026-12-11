# 非凸 lite 双目拓展安装

介绍非凸 lite 无人机双目拓展套件的完整硬件安装流程。

套件以 D430 双目深度相机为核心，通过 FPC 排线、驱动板与 USB3\.0 Type\-C 软排线，把视觉数据接入机载计算平台。教程先认识全部硬件物料与学习目标，再按安装流程分五步推进：相机排线接入与支架预装、相机模组螺丝固定、驱动板连接与固定、模组上机架、Type\-C 软排线连接与布线。每一步都标注防呆方向、螺丝规格与扭力要点，帮助识别排线虚接、挤压损伤等安装隐患，完成符合布线规范的整机装配。

<div style="background-color: #fff3e6; border: 1.5px solid #ffb366; border-radius: 14px; padding: 14px; display: flex; align-items: flex-start; gap:10px;">
  <span style="font-size:18px;">💡</span>
  <div style="font-size:15px; color:#222; line-height:1.6;">
    <strong>安装要点：</strong>FPC 排线插接务必核对防呆方向、平稳插到底，按压至卡扣锁止；螺丝对角均匀锁紧、控制扭力，防止压伤电路板与碳纤机架；所有走线避开桨叶转动区域，防止飞行时线材被刮蹭拉扯。
  </div>
</div>


# 课程大纲

本教程按照"课程准备 → 五步安装流程"的顺序展开，内容如下：

|序号|阶段|主要内容|
|---|---|---|
|1|课程准备与硬件认识|学习目标、硬件物料清单、物料全家福|
|2|相机排线接入与支架预装|J1 排线插入、出线槽、摄像头卡入支架|
|3|相机模组螺丝固定|M1\.6×2、M2×2 暂不拧紧|
|4|驱动板连接与固定|J2 排线、驱动板对角锁紧|
|5|模组上机架|拆机架三螺丝、模组装入锁紧|
|6|Type\-C 软排线连接与布线|接驱动板、接机载平台、避开桨叶|

# 一、课程准备与硬件认识

## 1\.1 学习目标

- 认识非凸 lite 双目拓展套件全部硬件物料，熟悉 D430 相机、驱动板、各类排线、紧固件的用途；

- 掌握 D430 双目相机模组的装配步骤，学会 FPC 排线插接，能识别排线虚接、挤压损伤等安装隐患；

- 能够独立完成双目模组在无人机机架上的整机装配，掌握螺丝锁紧扭力要点，避免压损电路板、碳纤机架；

- 学会无人机机载外设线缆布线规范，做到线材避开桨叶危险区域，完成双目拓展硬件的完整安装。

## 1\.2 硬件准备

|类别|物料|
|---|---|
|无人机平台 / 深度相机套件|D430 相机、D430 驱动板模组、连接排线、USB3\.0 Type\-C 软排线|
|3D 打印支架 / 紧固件|3D 打印支架、M1\.6×3 杯头螺丝、M2×3 杯头螺丝|
|工具|H1\.5、H2\.0 六角螺丝刀套装|

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-02-img-03.jpg" width="950">
    <figcaption>双目拓展套件全部硬件物料全家福：无人机平台、D430 相机、驱动板、排线、紧固件与工具</figcaption>
</figure>

# 二、相机排线接入与支架预装

本阶段把排线 J1 接头接入摄像头，再将摄像头连同排线装入 3D 打印支架。

将排线 J1 接头对准摄像头 J1 接口，核对防呆方向后平稳插入，按压至卡扣锁止。检查接头无松动歪斜，保证接触可靠，防止虚接故障。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-04-img-01.jpg" width="950">
    <figcaption>D430 相机模组与 FPC 排线：红框为摄像头 J1 接口，核对防呆方向后插入</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-04-img-02.jpg" width="950">
    <figcaption>排线 J1 接头平稳插入摄像头 J1 接口，按压至卡扣锁止</figcaption>
</figure>

将摄像头排线放置于支架预留的出线槽，把摄像头卡入支架定位结构中，放平贴紧到位，保证摄像头镜头对准支架窗口，排线平顺无弯折挤压，避免排线被壳体刮伤。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-04-img-03.jpg" width="950">
    <figcaption>将排线放入支架预留出线槽，把摄像头卡入支架定位结构</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-04-img-04.jpg" width="950">
    <figcaption>摄像头放平贴紧支架，镜头对准支架窗口，背面金属板与定位结构贴合</figcaption>
</figure>

# 三、相机模组螺丝固定

本阶段用 M1\.6 与 M2 螺丝把相机模组固定到支架，注意 M2 螺丝暂不拧紧，为驱动板安装预留微调余量。

将相机模组贴紧支架定位面，取 2 颗 M1\.6×3 杯头螺丝，分别装入两侧固定孔位，确保模组无偏移、松动。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-05-img-01.png" width="950">
    <figcaption>相机模组贴紧支架定位面，红框为两侧固定孔位</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-05-img-02.png" width="950">
    <figcaption>取 2 颗 M1.6×3 杯头螺丝装入两侧固定孔，红框为 M1.6 孔位</figcaption>
</figure>

取 2 颗 M2×3 杯头螺丝，对准支架顶部两处固定孔位，依次拧入螺丝，暂不完全拧紧，预留微调余量，防止相机驱动模块无法安装。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-05-img-03.png" width="950">
    <figcaption>取 2 颗 M2×3 杯头螺丝对准支架顶部孔位，红框为 M2 孔位</figcaption>
</figure>

# 四、驱动板连接与固定

本阶段用连接排线 J2 接驱动板，再把驱动板固定到支架顶部并对角锁紧。

将连接排线 J2 接头对准驱动板 J1 接口，核对防呆方向后平稳插入，按压至卡扣锁止，检查接头无松动歪斜，保证接触可靠，避免虚接。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-06-img-01.png" width="950">
    <figcaption>连接排线 J2 接头对准驱动板 J1 接口，红框为驱动板插接部位</figcaption>
</figure>

将驱动板对准支架顶部定位孔位放平放入，取剩余螺丝装入对应孔位，对角均匀锁紧，控制扭力，防止压伤电路板，锁紧后确认驱动板固定牢靠无晃动。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-06-img-02.png" width="950">
    <figcaption>驱动板对准支架顶部定位孔放平放入，红框为 J2 连接部位</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-06-img-03.png" width="950">
    <figcaption>驱动板放入支架定位结构，确认接口无松动歪斜</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-06-img-04.png" width="950">
    <figcaption>剩余螺丝装入对应孔位、对角均匀锁紧，红框为驱动板固定孔</figcaption>
</figure>

# 五、模组上机架

本阶段拆下机架前方螺丝，把装好驱动板的相机模组固定到无人机前部安装位。

拆下无人机机架前方三颗固定螺丝，螺丝妥善收纳留存，后续用于摄像模组的装配固定，拆卸时注意不要划伤碳纤机架。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-07-img-01.png" width="950">
    <figcaption>拆下无人机机架前方三颗固定螺丝，妥善收纳</figcaption>
</figure>

将相机模组对准无人机前部安装位，对齐三处孔位，使用之前拆下的螺丝装入锁紧，固定时力度适中，避免压损碳板与模组，确认模组安装平整牢固。

<div style="display:flex; gap:12px; justify-content:center; margin:16px 0; align-items:flex-start; flex-wrap:wrap;">
  <div style="flex-shrink:0; flex-basis:100%; text-align:center; max-width:49%;">
    <img src="../images/双目视觉/拓展安装/slide-07-img-03.png"
         style="max-height:320px; object-fit:contain; width:100%; height:auto;">
    <div style="margin-top:12px; font-size:1.1em;">相机模组对准无人机前部安装位、对齐三处孔位，红框为定位孔</div>
  </div>

  <div style="flex-shrink:0; flex-basis:100%; text-align:center; max-width:49%;">
    <img src="../images/双目视觉/拓展安装/slide-07-img-04.png"
         style="max-height:320px; object-fit:contain; width:100%; height:auto;">
    <div style="margin-top:12px; font-size:1.1em;">用拆下的螺丝装入锁紧，红框为固定部位，确认模组平整牢固</div>
  </div>
</div>

# 六、Type\-C 软排线连接与布线

本阶段用 USB3\.0 Type\-C 软排线连接驱动板与机载计算平台，并完成走线布置。

取 USB3\.0 Type\-C 软排线，对准驱动板上的 Type\-C 接口平稳插入，插到底确认卡紧，理顺线缆，避免线材弯折挤压，防止接触不良。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-08-img-01.png" width="950">
    <figcaption>USB3.0 Type-C 软排线，红框为 Type-C 接头，对准驱动板接口</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-08-img-02.png" width="950">
    <figcaption>Type-C 接头插入驱动板接口、插到底卡紧，红框为接口部位</figcaption>
</figure> 

将 USB3\.0 Type\-C 排线另一端接入机载计算平台的对应接口，插紧到位，合理排布走线，避开桨叶转动区域，防止飞行时线材被刮蹭拉扯。

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-08-img-03.png" width="950">
    <figcaption>排线另一端接入机载计算平台对应接口，红框为平台接口</figcaption>
</figure>

<figure style="flex:1; text-align:center;">
    <img src="../images/双目视觉/拓展安装/slide-08-img-04.png" width="950">
    <figcaption>合理排布走线、避开桨叶转动区域，红框为走线固定部位</figcaption>
</figure> 

# 七、操作视频

<p >
  <video width="950" controls>
    <source src="https://diffrobots.oss-cn-hangzhou.aliyuncs.com/nju-wiki/%E5%8F%8C%E7%9B%AE%E8%A7%86%E8%A7%89/%E8%A7%86%E8%A7%89%E5%AE%89%E8%A3%85.mp4" type="video/mp4">
  </video>
</p>



