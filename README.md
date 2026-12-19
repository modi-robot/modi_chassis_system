<p align="center">
  <img src="docs/image/modi.png" alt="墨的智能 MODI" width="300">
</p>

<h1 align="center">MODI CHASSIS SYSTEM</h1>

<p align="center">
  面向 MODI 四舵轮底盘的控制、建图、定位与导航 Web 示教器
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Access-Browser-2f80ed" alt="Browser Access">
  <img src="https://img.shields.io/badge/Visualization-2D%20%7C%203D-5c6bc0" alt="2D and 3D Visualization">
  <img src="https://img.shields.io/badge/Control-Chassis-00a67e" alt="Chassis Control">
  <img src="https://img.shields.io/badge/SLAM-Mapping%20%7C%20Localization-8e44ad" alt="Mapping and Localization">
  <img src="https://img.shields.io/badge/Diagnostics-Logs%20%7C%20Faults-d32f2f" alt="Logs and Fault Diagnostics">
</p>

<p align="center">
  <a href="docs/frontend-user-guide.md"><strong>用户使用手册</strong></a>
  ·
  <a href="#主要功能"><strong>主要功能</strong></a>
  ·
  <a href="#底盘界面"><strong>界面说明</strong></a>
  ·
  <a href="#开始使用"><strong>快速开始</strong></a>
  ·
  <a href="#安全提示"><strong>安全提示</strong></a>
</p>

---

## 系统简介

MODI CHASSIS SYSTEM 为 MODI 提供底盘控制、状态管理、参数配置与故障诊断能力。 配套的 MODI CHASSIS SCOPE 将常用功能集中到浏览器中，无需安装桌面客户端，即可完成从手动控制移动、建图、定位、导航的完整操作流程。

系统服务随设备开机自动启动。操作终端与设备网络连通后，通过浏览器访问设备地址即可进入控制页面。

## 主要功能

| 功能           | 说明                                                                                                     |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| 安全与设备状态 | 集中显示急停、上下电、双电池电量、导航状态、连接状态、SLAM模式、关节紧急报文、一键回充、系统的关机与重启 |
| 实时3D视图     | 显示磁盘地图；建图期间累计显示建图帧及实时底盘位姿                                                       |
| 实时2D视图     | 显示栅格地图、实时底盘位姿、目标点、规划路径                                                             |
| 手动控制       | 支持阿克曼转向和全向纯平移虚拟摇杆                                                                       |
| 建图与定位     | 启动建图、保存地图、选择地图和重定位                                                                     |
| 地图编辑       | 绘制线段/矩形/多边形虚拟墙，擦除地图，确认提交或放弃编辑                                                                                     |
| 路径导航       | 编辑路径点，保存 JSON，执行循环或单次导航                                                                |
| 参数配置       | 配置最大线速度、最大角速度、线加速度和角加速度                                                           |
| 充电桩设置     | 通过 SDK 查询、保存当前地图 map.yaml 的桩位，保存后从 System 读回确认；不读取旧 map_metadata.yaml 的桩位 |
| 系统诊断       | 查看操作日志、CAN 抓包、导出完整日志、查询错误码及管理软件版本                                                 |

## 底盘界面

页面由顶部状态栏、左侧底盘视图和右侧功能标签页组成。

![MODI CHASSIS SCOPE 底盘控制界面](docs/image/user-guide/01-overview.png)

右侧主标签页：

- `控制`：屏幕摇杆、方向安全感知、舵轮和轮毂反馈；
- `配置`：底盘运动参数和充电桩位置；
- `建图与导航`：建图、地图编辑、路径制作和导航；
- `系统`：操作日志、版本、升级、通信设置和错误码查询。

# 开始使用

1. 打开操作终端上的浏览器，进入设备部署人员提供的 MODI CHASSIS SCOPE 地址；常用地址格式为 `http://<设备地址>:8088`。
2. 确认页面顶部连接状态显示“已连接”。
3. 确认电机状态，关节紧急报文。
4. 确认底盘周围障碍物，再进行上电和运动操作。

界面的详细使用方式请查看：[MODI Chassis Scope 用户操作手册](docs/frontend-user-guide.md)

# 安全提示

> 四轮舵轮底盘运动、导航和参数修改均可能引发设备动作或安全事故。仅允许经过培训的人员操作，软件急停不能替代物理急停。

- 首次操作从低速比例开始，并确认各舵轮和底盘的实际运动方向。
- 上电、建图或导航前清空底盘工作区域，确认地图、定位、传感器和物理急停正常。
- 修改运动参数、地图或路径后，必须在安全区域内进行低速验证。
- 切换手动、导航或手柄控制前，确认底盘周围及行驶路径处于安全状态。
- 出现异常时立即停止运动；必要时触发物理急停，排除故障后再恢复运行。

# 发布包中的文档位置

MODI CHASSIS SYSTEM 发布压缩包内包含完整的 MODI Chassis Scope 用户手册和截图：

```
share/modi_chassis_scope/docs/
├── frontend-user-guide.md
└── image/user-guide/
```

手册包含完整目录、19 章和 32 张编号配图，包含版本列表下载、安装确认、切换与重启的逐步说明。3D 总览和地图全貌配图读取实际底盘的模型、地图与状态，其余演示配图以图中标注为准。

文档可随发布包离线查看，图片使用相对路径，不依赖外部网站。
