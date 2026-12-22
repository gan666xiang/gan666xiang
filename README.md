# Hi, I'm gan666xiang 👋

**Robotics Systems & Embedded Linux Engineer**  
聚焦 **嵌入式 Linux 系统开发**、**多传感器融合感知**、**实时总线与异构域控通信（SocketCAN / DDS / SOME/IP）** 以及 **人形机器人与移动平台的实机闭环运动控制**。

![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Embedded%20Linux-FCC624?style=flat&logo=linux&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat&logo=ros&logoColor=white)
![NVIDIA Orin](https://img.shields.io/badge/NVIDIA%20Orin-76B900?style=flat&logo=nvidia&logoColor=white)

---

## Featured Projects · 核心实机工程项目

### 1. 🤖 [g1-onboard-box-carry](https://github.com/gan666xiang/g1-onboard-box-carry) — Unitree G1 人形机器人纯机载全自动搬箱闭环系统
> **技术栈**：Jetson Orin NX · Python · CycloneDDS · ROS 1/UDP 跨生态桥 · ZED 2i 双目 · Livox Mid-360 · 双 Dex3-1 灵巧手

- **零训练纯机载闭环**：无需外部 PC 与强化学习训练，在原厂高阶运控模式（`FSM 501`）下打通 **视觉/原始雷达近距融合跟踪 → 17 关节锁腰+双灵巧手稳态夹取 → Mid-360 厘米级抱箱回原位 → 安全释放** 全流程。
- **核心突破与实测指标**：
  - 攻克 29-DoF 漏锁 `WaistRoll/Pitch` 导致的抬臂塌腰跌倒问题（`kp=220` + `-0.035 rad` 俯仰补偿，抱箱行走 `IMU roll ≤ ±2.4°`）。
  - 治理 2100 Hz 回调抢占 Python GIL 引发的 40% RPC 丢包，压测恢复 **100% 零丢包**。
  - 绕过 `/body_cloud` 0.58 m 盲区，直订原始 `/livox/lidar` 动态扣桌面提取箱顶前沿，近距稳停 **`X=0.27~0.29 m, Y≈0.00 m`**；基于 17 维 CSV 波形定位并根治抱箱纯横移自绊，回位精度 **`4.1~5.0 cm / 2.8°~3.7°`**。

**🎬 实机全自动搬箱闭环演示**（点击直接在线播放）：

https://github.com/user-attachments/assets/160bfaf4-6b71-4853-afd4-bf9f7fdff6ac

---

### 2. 🚁 [uav-mdc610-autonomy](https://github.com/gan666xiang/uav-mdc610-autonomy) — 华为 MDC610 异构平台无人机自主感知与跨核通信核心模块
> **技术栈**：Embedded Linux (ARM64) · C++14 · SocketCAN · DDS & MBUF · SOME/IP · NCLink UDP · 昇腾 DVPP/NPU · Clang 交叉编译

- **异构双核全链路架构**：基于车规级 MDC610（昇腾 ARM64 SoC AUTOSAR AP + 英飞凌 TC39x MCU AUTOSAR CP），构建面向六旋翼无人机低空避障的 **5 层通信体系**与多传感器实时处理链路。
- **核心突破与工程排障**：
  - 定位并根治高频 `can0` 抢占低频 `can2` 导致的 **Linux SocketCAN `poll()` 饥饿问题**（`O_NONBLOCK` 排空至 `EAGAIN`，接收线程 CPU `<5%`）。
  - 实现自定义二进制 **NCLink UDP** 逐字节状态机解析、300 MB 自动轮转二进制黑匣子与 10 Hz 无线遥测速率解耦，基于 `shutdown(SHUT_RDWR)` 与条件变量谓词实现多线程优雅退出。
  - 解决 MBUF 共享内存池耗尽断流与 16 位无符号航向角溢出；编写 `Clang aarch64` 交叉编译与 `setsid` + `trap EXIT` 事务型多进程守护脚本。

**🎬 实机试飞视频 1：户外多障碍自主避障飞行实录**

https://github.com/user-attachments/assets/09e2677c-1c85-4891-9804-2e714cc2b3ab

**🎬 实机试飞视频 2：自主起降与悬停稳定性测试**

https://github.com/user-attachments/assets/66cfa711-02f0-45d7-883b-4b57bad1312d

---

### 3. 🏍️ [self-balancing-two-wheeler-ros2](https://github.com/gan666xiang/self-balancing-two-wheeler-ros2) — 基于 ROS 2 与 SocketCAN 的低速自平衡两轮车抗扰控制系统
> **技术栈**：NVIDIA Orin · Embedded Linux · ROS 2 Humble (C++17) · SocketCAN · Eigen3 · ADRC (LESO) · Decoupled Roll MPC-ESO

- **全栈嵌入式控制闭环**：基于 Linux SocketCAN 接入三路物理 CAN（前后轮毂驱动、前轮转向 EPS、IMU/INS），完成协议位解码、坐标系符号统一与 **100 Hz 周期性 C++ 闭环控制**及 ROS 2 Bag 波形复盘。
- **控制算法与实车验证**：
  - 针对近零速侧偏模型奇异性，在固定转向约束下设计 **三阶 LESO ADRC 抗扰控制器**（适配正反转不对称名义增益），并在 19 组实车记录中验证抗挂物扰动性能（侧倾角标准差 `0.417°`，后轮转矩 RMS `10.776 N·m`，优于同工况 LQR）。
  - 集成 **Decoupled Roll MPC-ESO**（Eigen Cholesky 求解）与车速观测器，配套 GTest 单元测试与 Python 数值一致性验证。

**🎬 实车测试视频 1：户外低速直线行驶自平衡测试**

https://github.com/user-attachments/assets/43234c2f-a6f7-4be5-8a85-0185f6394ea3

**🎬 实车测试视频 2：原地定车抗扰自平衡近景测试**

https://github.com/user-attachments/assets/66fd769b-6c14-4281-949d-be20e97fe75e

---

## Technical Stack · 技术栈概览

| 领域 | 核心技能与工具 |
| :--- | :--- |
| **嵌入式系统与语言** | C/C++ (C++14/17), Python, Bash/Shell, Embedded Linux (ARM64), POSIX 多线程与并发同步, Clang/CMake 交叉编译 |
| **机器人中间件与总线** | ROS 2 (Humble/Foxy), ROS 1 (Noetic), Eclipse CycloneDDS, AUTOSAR AP (`ara::com`), Linux SocketCAN (`PF_CAN`), SOME/IP, 自定义二进制 UDP |
| **感知与定位融合** | Livox Mid-360 / RS-LiDAR-M1 点云处理（Patchwork 地面分割、聚类与卡尔曼跟踪）, FAST-LIO2, ZED 2i 双目测距与 ArUco IPPE 消歧, 昇腾 DVPP/NPU |
| **运动控制与规划** | ADRC (三阶 LESO), LQR, MPC-ESO, Unitree G1 (`LocoClient` / `rt/arm_sdk` / Dex3-1), EgoPlanner 工程适配与安全状态机 |

---

## Engineering Principles · 工程方法论

- **数据驱动排障**：坚持用 CSV 遥测波形、黑匣子二进制日志与实时抓帧数据定位物理与并发根因，拒绝盲目调参。
- **安全前置设计**：短租期控制指令、手动接管总线静默、看门狗温度/电量保护、余弦平滑接管退权、原子化进程组启停。
- **金字塔分步验收**：只读传感器验证 → 零动作干跑 → 单元测试/单模块验收 → 半自动联调 → 全自动闭环。
