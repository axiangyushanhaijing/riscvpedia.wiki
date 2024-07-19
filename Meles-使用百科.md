Welcome to the riscvpedia wiki!
本wiki主要介绍Meles使用相关
## 前言

 **单片机（Microcontroller Unit, MCU）**：

- 单片机是一种集成电路芯片，它将微处理器、存储器、可编程输入输出外设等集成在一个芯片上。
- 单片机通常用于控制应用，如自动化设备、家用电器、汽车电子等。
- 它们具有较低的功耗和成本，适合于嵌入式系统。
- 单片机的编程语言通常包括C语言、汇编语言等。



**开发板（Development Board）**：

- 开发板是一种硬件平台，它通常包含一个或多个微处理器或单片机，以及其他必要的电子组件，如电源、接口、扩展插槽等。
- 开发板设计用来帮助开发者快速原型设计、测试和开发软件或硬件。
- 它们通常提供丰富的接口和扩展能力，方便开发者连接各种传感器、显示器和其他外围设备。
- 开发板可以基于不同的处理器架构，Meles就是基于RISC-V架构。

简而言之，单片机是开发板中的一个核心组件，而开发板则是一个更广泛的平台，它可能包含单片机以及其他许多用于开发和测试的硬件资源。开发者可以使用开发板来开发基于单片机的应用程序。

Milk-V 系列产品是深圳群芯闪耀科技公司[^1]旗下产品。登录[[https://milkv.io/](https://link.zhihu.com/?target=https%3A//milkv.io/)](https://link.zhihu.com/?target=https%3A//milkv.io/)可以更好的了解Milk-V系列产品。

目前该公司旗下共有Duo、Pioneer、Mars、Meles、Vega等五个系列产品。

Milk-V Meles 是一款信用卡大小的单板计算机（SBC）（也就是我们常说的开发板），基于 TH1520 芯片构建.

## 硬件参数介绍
![Meles硬件参数示意图](https://pic1.zhimg.com/80/v2-e144ffbc0b7b693cf4d1722660e0721c_720w.webp)

其中数字点对应介绍如下图
![img](https://pic4.zhimg.com/80/v2-dcdbde16f6c7a54004f639bb8cf1f767_720w.webp)

![img](https://pic3.zhimg.com/80/v2-decd3f82cae4633a2a3cb591f5d9c176_720w.webp)

如图所示，对应了Meles的版本v1.2


### 供电：

Meles 使用 USB Type-C 端口供电和通信。

**推荐使用** PC/笔记本电脑 USB 端口供电。

**这点很重要，Meles启动之后的一系列软件运行，都需要大功率电源支持。使用者需要额外关注**

要为 Meles 独立供电，可以使用带有 USB Type-C 端口的 5V/3A 电源适配器。可以使用 USB PD/QC 电源适配器，而不用担心损坏电路板，因为 PD/QC 会检测到 Meles 只支持 5V ，因此适配器将输出 5V 。

当使用 Meles 提供的 PoE 功能时，可以通过将 DC +5V 直接连接到 PIN#2 和 PIN#4 来为 Meles 供电。除此之外，还需要连接 GND 引脚，比如 PIN#6 和 PIN#9 。**目前在本wiki中该功能尚未使用到。**



### 处理器

Meles 中使用的 T-HEAD TH1520 SoC 是一款高性能处理器。

- CPU

- - RISC-V 64GCV C910*4 @2.0GHz
  - 每个核包含 64KB I Cache 和 64KB D Cache
  - 1MB 共享 L2 Cache
  - 支持 TEE 和 REE, 可以在启动状态下配置
  - 支持自定义和RISC-V兼容接口的多核调试框架
  - 独立电源域，支持DVFS



- GPU

- - OpenCL 1.1/1.2/2.0
  - OpenGL ES 3.0/3.1/3.2
  - Vulkan 1.1/1.2
  - Android NN HAL



- NPU

- - 支持 4TOPS@INT8, 最高 1GHz
  - 支持 TensorFlow, ONNX, Caffe
  - 支持 CNN, RNN, DNN



- Decode

- - Real-time decoder, 支持 H.265/H.264/VP9/8/7/6/AVS/AVS+/AVS2.0/VC1/MPEG4
  - 支持 H.264 BP/MP/HP@level 5.1 解码, 最大支持 4K 分辨率
  - 支持 H.265/HEVC Main Profile@level 5.1 解码, 最大支持 4K 分辨率
  - 支持 VP9 Profile-2 解码, 最大支持 4K 分辨率
  - 支持 AVS2.0 解码, 最大支持 4K 分辨率
  - 支持 VP6/7/8/AVS/AVS+/VC1/MPEG4 解码, 最大分辨率 1920x1080
  - 最大解码能力 4K@75fps



- Encode

- - 支持 H.264 BP/MP/HP(level4.2) 编码, 最大支持 4K 分辨率
  - 支持 H.265/HEVC Main Profile 编码, 最大支持 4K 分辨率
  - 仅支持 I-frames and P-frames
  - 最大编码能力 4K@40fps

### 内存

Meles 内存规格为 LPDDR4x 4266MT/s，提供 4GB / 8GB / 16GB 三个内存大小的版本选择。

### 网络

Meles提供千兆以太网端口。从测试结果来看，最大带宽至少为 930 Mbits/sec。

### Micro SD Card 接口[]

Micro SD 卡接口引脚定义如下所示。
![image](https://github.com/user-attachments/assets/1e7f6c69-f9a5-45d1-a7bc-edd994662776)

### eMMC 接口 [^2]

高性能 eMMC 模块是 Meles 系统存储的最佳选择。目前Meles提供 8GB/16GB/32GB/64GB/128GB 的 eMMC 模块。

eMMC 插座引脚定义如下所示。
![image-20240710161429639](https://github.com/user-attachments/assets/48ae24af-a2ba-4bd0-a99a-d707b493ae6d)

### USB 接口

Meles 有四个 USB-A 连接器。所有都是 USB 3.0 规格。它可以支持任何通用的 USB 电脑键盘和鼠标。它还可以与 USB 存储器、USB 到 MIDI 转换器以及几乎任何其他具有 USB 功能的设备/组件一起使用。

### HDMI 接口[^3]

Meles配备了一个HDMI连接器。支持的最大分辨率为 4k@60Hz，任何 HDMI 显示器都可以作为 Meles 的显示器。
 
HDMI 接口引脚定义如下所示。
![image-20240710161514145](https://github.com/user-attachments/assets/4413ba00-76f9-4846-ad9e-1c28a062fc5a)

### DSI 接口[^4]

DSI 接口可用于 MIPI 显示。

### CSI1/CSI2 接口[^5]

DSI 接口可用于 MIPI 摄像头。

### 音频接口[](https://link.zhihu.com/?target=https%3A//milkv.io/zh/docs/meles/hardware/meles-main-board%23%E9%9F%B3%E9%A2%91%E6%8E%A5%E5%8F%A3)

Meles 配备了一个标准的3.5毫米音频插孔。当没有 HDMI 电缆时，音频插孔是产生声音所必需的。可以使用插孔通过扬声器或耳机播放音频。这需要您使用桌面音量控制进行配置。
风扇

| PIN# | 名称 |
| -----| -----  |
| 1 |  PWM |
| 2 | +5v |

### LED

Meles 有电源 LED 和用户 LED。

电源指示灯为绿色。当 Meles 通电时，它总是亮着的。

用户指示灯为蓝色。它可以通过软件进行控制。默认情况下，当内核运行时它会一直闪烁。

### 按键

Meles 提供了三个按钮，重置按钮，下载按钮和 eMMC 启动按钮。

Reset（重置）按钮用作硬件重置按钮。短按该按钮可重新启动系统。

下载按钮用于固件闪存/升级。

eMMC 启动按钮用于设置首先从 eMMC 启动。

### JTAG 调试接口[^6]

Meles 配备了用于内部调试的 JTAG 接口。

JTAG 接口引脚定义如下所示。

![image-20240711090210249](https://github.com/user-attachments/assets/03cde2c8-9d74-4a32-8ab4-9c4a37250b85)

### 40 PIN GPIO[^7]

Meles 配备 40pin GPIO 接口，与市面上大多数传感器应用接口兼容。

**提示**： 兼容性以实际使用为准。

- Meles 有一个40针的扩展连接器。每类引脚使用不同颜色标记。
![image-20240718141149757](https://github.com/user-attachments/assets/ca27c6f1-e883-40f4-ac2f-91d8c3ea2b3d)

注意：对于新手开发者而言，前期需注意gnd\tx\rx引脚位置。也就是关注pin6,pin8,pin10的引脚位置。

![image-20240718144855935](https://github.com/user-attachments/assets/a6c3ff5c-6862-45af-8e9a-8023d5e45547)


**tips：**

以上参数属于开发板的硬件特性，并不要求使用者全部掌握，可在工作学习中逐步掌握，部分内容在文章末尾给出解释。

## 烧录Meles 

烧录有两种形式，eMMC口烧录和SD卡烧录。

### 搭建工作环境

#### 使用串口终端[](https://milkv.io/zh/docs/meles/getting-started/setup#使用串口终端)

#### USB 转 TTL 串口模块[](https://milkv.io/zh/docs/meles/getting-started/setup#usb-转-ttl-串口模块)

USB 串口模块的引脚定义如下：

给出常见的两种种串口模块示意图
