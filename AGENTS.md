# AGENTS.md — 嵌入式 Linux 音视频 / IPC 学习与实战路线

## 1. 学习目标

目标岗位方向：

- 嵌入式 Linux
- IPC（IP Camera，网络摄像机）
- 车载 DVR
- Camera / ISP
- H.264 / H.265
- RTSP / RTP / RTCP
- TCP/IP / UDP / Socket
- C/C++ 多进程、多线程
- LVGL / GUI
- Linux 驱动与应用开发

最终目标不是只会背概念，而是完成一个可以运行、调试、解释并写进简历的项目：

> 基于嵌入式 Linux 的网络摄像头：摄像头采集 → ISP → YUV → H.264/H.265 编码 → RTP/RTSP 推流 → PC/VLC 实时播放。

---

## 2. 学习原则

1. 以 C 语言为主线，不重新从 C 基础开始。
2. 优先理解数据流和模块之间的关系，再学习 API。
3. 每学习一个协议或模块，都尽量做一个可运行的小实验。
4. 先在 PC Linux 环境验证概念，再迁移到开发板。
5. 不要求一开始实现 H.264/H.265 编解码器；优先学习如何调用硬件/软件编码解码接口。
6. 不把 Linux 学习变成纯命令背诵，重点放在 Linux C、进程、线程、网络、设备和音视频。
7. 所有学习内容都要尽可能对应目标岗位招聘要求。

---

# 3. 总体技术路线

```text
C / C++
   │
   ├── Linux C
   │      ├── 文件 IO
   │      ├── 进程
   │      ├── 线程
   │      ├── mutex / condition variable
   │      ├── pipe / shared memory
   │      └── select / poll / epoll
   │
   ├── 网络编程
   │      ├── Socket
   │      ├── TCP
   │      ├── UDP
   │      └── IP
   │
   ├── 音视频基础
   │      ├── YUV
   │      ├── RGB
   │      ├── Frame
   │      ├── I / P / B Frame
   │      ├── GOP
   │      ├── FPS
   │      ├── Bitrate
   │      └── Resolution
   │
   ├── 视频编码
   │      ├── H.264
   │      ├── H.265 / HEVC
   │      ├── Encoder
   │      └── Decoder
   │
   ├── 流媒体
   │      ├── RTP
   │      ├── RTCP
   │      └── RTSP
   │
   └── Embedded Linux Camera
          ├── Linux
          ├── V4L2
          ├── Camera Sensor
          ├── MIPI CSI
          ├── ISP
          ├── Hardware Encoder
          └── RTSP Server
```

---

# 4. 阶段一：Linux C 基础

## 必须掌握

### 4.1 文件 IO

学习：

- open
- read
- write
- close
- lseek
- ioctl

目标：

能够理解 Linux 中“设备也可以通过文件描述符访问”的思想。

---

### 4.2 进程

学习：

- fork
- exec
- wait / waitpid
- exit
- process ID
- 父子进程

练习：

实现一个父进程创建多个子进程的程序。

---

### 4.3 线程

学习：

- pthread_create
- pthread_join
- pthread_mutex
- pthread_cond
- pthread_exit

重点理解：

```text
多个线程
    ↓
共享内存
    ↓
竞争
    ↓
mutex / condition variable
    ↓
同步
```

---

### 4.4 Linux IPC

学习：

- pipe
- FIFO
- shared memory
- message queue
- semaphore

注意区分：

- IPC = Inter-Process Communication，Linux 语境下指进程间通信
- IPC = IP Camera，摄像机产品语境下指网络摄像机

---

# 5. 阶段二：Socket 网络编程

## TCP

掌握：

```text
Server:
socket
  ↓
bind
  ↓
listen
  ↓
accept
  ↓
recv/send
```

```text
Client:
socket
  ↓
connect
  ↓
send/recv
```

---

## UDP

掌握：

- socket
- sendto
- recvfrom
- sockaddr_in
- IP
- port

重点理解：

TCP：

- 面向连接
- 可靠
- 有序
- 有重传机制

UDP：

- 无连接
- 不保证到达
- 不保证顺序
- 延迟和开销通常更低

---

## Socket 实战

至少完成：

1. TCP Echo Server
2. TCP 多线程 Server
3. UDP Client/Server
4. 多客户端服务器
5. poll/epoll 网络服务器

---

# 6. 阶段三：音视频基础

## 6.1 YUV

重点：

- YUV420
- YUV422
- YUV444
- YUV420P
- NV12
- NV21

必须理解：

```text
Camera / Decoder
      ↓
     YUV
      ↓
Encoder / Display
```

---

## 6.2 视频帧

理解：

- Frame
- FPS
- Resolution
- Bitrate
- GOP
- I Frame
- P Frame
- B Frame

核心：

```text
I Frame = 相对完整的关键帧

P Frame = 参考之前帧进行预测

B Frame = 双向预测
```

---

# 7. 阶段四：H.264 / H.265

## H.264

学习：

- 视频编码基本思想
- 帧间预测
- I/P/B Frame
- GOP
- Bitrate
- NAL Unit
- SPS
- PPS
- IDR

重点理解：

```text
原始 YUV
   ↓
H.264 Encoder
   ↓
H.264 Bitstream
```

---

## H.265

重点理解：

- HEVC
- 与 H.264 的关系
- 更高压缩效率
- 更高计算复杂度
- 4K / 高分辨率场景

不要一开始研究 H.264/H.265 编码器内部算法实现。

目标是：

> 能看懂编码器 API、码流处理代码，并能正确调用硬件/软件编码器。

---

# 8. 阶段五：FFmpeg

学习：

- Demux
- Decode
- Encode
- Mux
- AVFormat
- AVCodec
- AVFrame
- AVPacket

先完成：

```text
MP4
 ↓
FFmpeg
 ↓
H.264
 ↓
Decode
 ↓
YUV
```

然后：

```text
YUV
 ↓
H.264 Encoder
 ↓
H.264 Bitstream
 ↓
保存文件
```

最终理解：

```text
封装格式 ≠ 编码格式

MP4  = Container
H.264 = Video Codec
AAC   = Audio Codec
```

---

# 9. 阶段六：RTP / RTCP / RTSP

## RTP

理解：

> RTP 负责承载实时音视频数据。

典型：

```text
H.264
  ↓
RTP Packet
  ↓
UDP
  ↓
Network
```

---

## RTCP

理解：

- 丢包统计
- 延迟
- 抖动
- RTP 会话控制/统计

---

## RTSP

理解：

> RTSP 主要负责控制媒体流会话。

重点认识：

```text
OPTIONS
DESCRIBE
SETUP
PLAY
PAUSE
TEARDOWN
```

理解：

```text
RTSP
  │
  └── 控制媒体会话

RTP
  │
  └── 承载实际媒体数据

RTCP
  │
  └── RTP 相关控制与统计
```

---

# 10. 阶段七：Camera / V4L2

## V4L2

学习：

- Video4Linux2
- /dev/video0
- device
- format
- buffer
- streaming

理解：

```text
Camera Sensor
      ↓
   V4L2
      ↓
   Buffer
      ↓
    YUV
```

重点学习：

- VIDIOC_QUERYCAP
- VIDIOC_S_FMT
- VIDIOC_REQBUFS
- VIDIOC_QUERYBUF
- VIDIOC_QBUF
- VIDIOC_DQBUF
- VIDIOC_STREAMON
- VIDIOC_STREAMOFF

不要求一次全部记住。

目标是：

> 能看懂 V4L2 摄像头采集程序。

---

# 11. 阶段八：ISP

ISP = Image Signal Processor。

理解：

```text
Camera Sensor
      ↓
 RAW Bayer
      ↓
     ISP
      │
      ├── Exposure
      ├── White Balance
      ├── Denoise
      ├── HDR
      ├── Color Processing
      └── Sharpen
      ↓
   YUV / RGB
```

重点不是立即学习 ISP 算法，而是理解：

> Sensor → ISP → YUV/RGB → Encoder/Display

---

# 12. 阶段九：购买开发板并进入真实硬件

推荐优先考虑：

> Rockchip RV1106 系列视觉开发板，例如 Luckfox Pico Pro / Max 等。

购买时重点确认：

- RV1106
- Linux 支持
- MIPI CSI
- 摄像头接口
- ISP
- H.264/H.265 硬件编码
- Ethernet
- SDK / BSP 是否完整
- 是否有官方 Wiki / 示例代码

不要为了性能直接购买 RK3588。

当前学习目标是：

> 摄像头 + Linux + ISP + 编码 + RTSP

不是跑 AI 大模型。

---

# 13. 阶段十：第一个完整项目

## 项目名称

> Embedded Linux IP Camera

## 目标

实现：

```text
MIPI Camera
     ↓
Camera Sensor
     ↓
ISP
     ↓
YUV
     ↓
H.264 / H.265 Hardware Encoder
     ↓
Encoded Bitstream
     ↓
RTP
     ↓
RTSP Server
     ↓
Ethernet
     ↓
PC
     ↓
VLC / FFplay
     ↓
实时视频
```

---

# 14. 项目拆解

## Project 1：Camera Capture

目标：

```text
/dev/video0
    ↓
V4L2
    ↓
YUV Frame
    ↓
保存为 .yuv
```

---

## Project 2：YUV Viewer

使用 FFmpeg 或其他工具：

```text
.yuv
 ↓
YUV420/NV12
 ↓
显示
```

目标是理解原始视频数据。

---

## Project 3：H.264 Encoder

```text
YUV
 ↓
Encoder
 ↓
xxx.h264
```

要求：

- 理解输入 buffer
- 理解输出 packet
- 理解 I/P Frame
- 理解 bitrate
- 理解 FPS
- 理解 GOP

---

## Project 4：RTSP Streaming

```text
H.264
 ↓
RTP
 ↓
RTSP
 ↓
Ethernet
 ↓
PC
```

PC 使用 VLC / FFplay 播放。

---

## Project 5：多线程 Camera Pipeline

建议设计：

```text
Thread 1
Camera Capture
      ↓
Queue
      ↓
Thread 2
Encoder
      ↓
Queue
      ↓
Thread 3
RTSP Streaming
```

使用：

- pthread
- mutex
- condition variable
- queue
- buffer pool

这一个项目就可以同时覆盖：

- Linux
- 多线程
- C
- Camera
- H.264
- RTSP
- 网络
- Buffer

---

# 15. 最终项目应该达到的程度

不要只做到：

> “官方 Demo 能运行。”

至少要自己理解：

```text
Camera → Buffer
Buffer → Encoder
Encoder → Bitstream
Bitstream → RTP
RTP → RTSP
RTSP → Network
Network → Player
```

并能够回答：

1. 为什么摄像头需要 ISP？
2. YUV 是什么？
3. H.264 和 H.265 是什么？
4. I/P/B 帧有什么区别？
5. GOP 是什么？
6. RTP 和 RTSP 有什么区别？
7. RTCP 是什么？
8. TCP 和 UDP 怎么选择？
9. 为什么实时视频经常使用 UDP？
10. V4L2 是什么？
11. `/dev/video0` 是什么？
12. 为什么要使用多线程？
13. Camera Buffer 为什么需要队列？
14. 编码器输入输出的数据分别是什么？
15. 如何定位视频卡顿、花屏、丢帧？

---

# 16. 面试对应关系

招聘要求：

> TCP/IP、UDP

对应：

```text
Socket + TCP + UDP 项目
```

招聘要求：

> RTSP、RTCP

对应：

```text
RTSP/RTP/RTCP 学习 + RTSP 推流项目
```

招聘要求：

> C/C++ 多进程、多线程

对应：

```text
Linux C + pthread + 多线程 Pipeline
```

招聘要求：

> H.264/H.265

对应：

```text
YUV → H.264/H.265 Encoder
```

招聘要求：

> ISP 图像处理

对应：

```text
Sensor → ISP → YUV
```

招聘要求：

> 系统移植、驱动开发

对应：

```text
Boot
 ↓
Kernel
 ↓
Device Tree
 ↓
Driver
 ↓
V4L2
```

招聘要求：

> UI / LVGL

对应：

```text
Linux UI / LVGL
```

---

# 17. Agent 使用说明

当使用专业 Agent 分析本项目时，不要让 Agent 直接给出泛泛的学习路线。

要求 Agent：

1. 根据本 AGENTS.md 分阶段分析。
2. 每次只推进一个阶段。
3. 对每个知识点给出：
   - 原理
   - Linux/C API
   - 最小实验
   - 常见错误
   - 面试问题
   - 与摄像头项目的关系
4. 优先给出可以运行的代码。
5. 代码必须解释关键 API。
6. 不允许为了“完整”一次引入大量无关知识。
7. 遇到硬件相关问题时，明确区分：
   - 通用 Linux
   - Rockchip BSP
   - 芯片硬件编码器
   - 厂商 SDK
8. 不确定的芯片 SDK/API/版本信息必须查阅官方文档，不允许编造。
9. 最终目标始终围绕“嵌入式 Linux IPC/车载 DVR 岗位”。
10. 每完成一个阶段，都给出一个可验证的结果。

---

# 18. 学习顺序

严格按照：

```text
01 Linux C
 ↓
02 Process / Thread
 ↓
03 Socket
 ↓
04 TCP / UDP
 ↓
05 YUV / Video Basics
 ↓
06 H.264 / H.265
 ↓
07 FFmpeg
 ↓
08 RTP / RTCP / RTSP
 ↓
09 V4L2
 ↓
10 Camera / ISP
 ↓
11 RV1106
 ↓
12 Hardware Encoder
 ↓
13 RTSP Server
 ↓
14 Multi-thread Pipeline
 ↓
15 完整 IPC 项目
```

不要一开始同时学习：

```text
Linux内核
驱动
ISP算法
H.265源码
FFmpeg源码
RTSP源码
```

这样很容易学崩。

先建立：

> **数据流 → API → 实验 → 项目**

再逐渐深入源码和底层实现。

---

# 19. 最终能力目标

完成本路线后，应能够独立解释：

```text
Camera Sensor
      ↓
MIPI CSI
      ↓
ISP
      ↓
V4L2
      ↓
YUV
      ↓
H.264/H.265 Encoder
      ↓
Bitstream
      ↓
RTP
      ↓
RTSP
      ↓
TCP/UDP
      ↓
Network
      ↓
VLC / FFplay
```

并能够使用 C/C++ 在 Linux 上完成其中关键模块的开发、调试和问题定位。

这就是本学习项目的最终目标。

---

# 20. 学习进度记录（会话间同步用）

> 此节由 opencode 会话持续更新，用于跨机器/跨会话接续上下文。

## 20.1 学习者背景

- 有 MCU（STM32/51）开发基础，熟悉寄存器、中断、裸机主循环
- C 语言基础可用，不需要从 C 语法教起
- 教学偏好：不刷 API，用最少案例直击多线程/Socket/V4L2，每个案例面向最终 IPC 项目
- 每个实验后要求学习者回答一个思考题（如"去掉 mutex 会怎样"）

## 20.2 开发环境

- Windows 主机：16GB 内存，8核16线程
- VMware 虚拟机：Ubuntu 22.04，4核 / 6~8GB + 8GB swap（swapfile 已配置）
- 虚拟机网络：NAT 模式，网卡 ens36；已修复 NetworkManager managed=false 问题（改为 true）
- SSH：虚拟机装好 openssh-server，Windows 可 ssh ji@<IP> 登录（IP 是 DHCP 动态的，连接前先 ip addr 查看）
- 虚拟机内已安装 opencode、VS Code Remote-SSH 可用
- Git 仓库：GitHub jwp11/embedded-linux-learning，本地路径 F:\嵌入式linux开发，已配置 core.autocrlf=input

## 20.3 硬件计划

- 已有：i.MX6ULL 开发板（练 Linux 基本功用，无 ISP/硬编码）
- 计划购买：立创泰山派 RK3566（4G+0G 或 2G+16G）+ OV5695 MIPI 摄像头，或 Luckfox Pico Max (RV1106) + SC3336/MIS5001
- 项目方向：V4L2 -> YUV -> H.264 硬编 -> RTP/RTSP 推流，PC 用 VLC 播放
- RTSP 推流在局域网内测试即可，不需要云服务器

## 20.4 已完成

- [x] 实验1 文件 IO：mycp.c 文件复制程序（open/read/write/close），跑通
- [x] 概念：fd 与文件位置指针、"一切皆文件"、read 返回 0 = EOF
- [x] 概念：MCU 直接操作寄存器 vs Linux 通过内核驱动 + /dev 设备文件操作硬件

## 20.5 进行中

- [ ] 案例1 多线程队列 queue_demo.c（pthread + mutex + cond 生产者消费者，模拟采集->编码管线），代码已给出，待编译运行
- [ ] 案例2 TCP echo（server + client），代码已给出，待编译运行

## 20.6 下一步

1. 编译运行案例1、案例2（目录约定：虚拟机 ~/lab/01_fileio、~/lab/02_thread、~/lab/03_socket）
2. 之后进入 V4L2 采集程序（先用虚拟机 USB 摄像头/UVC 测试）
3. 再往后按第 18 节顺序推进

## 20.7 协作约定

- 学习者自己动手写代码/执行命令，Agent 只讲解和指导
- 出 bug 时贴报错+代码给 Agent 分析
- 重要代码提交到 git 仓库，作为跨机器同步和简历素材
