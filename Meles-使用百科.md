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
### Meles简介
Milk-V 系列产品是深圳群芯闪耀科技公司<sup>1</sup>旗下产品。登录 [[https://milkv.io/]] 可以更好的了解Milk-V系列产品。
目前在官网 https://milkv.io/zh/meles#buy 给出了购买链接，遗憾的是显示已下架。
目前该公司旗下共有Duo、Pioneer、Mars、Meles、Vega等五个系列产品。

Milk-V Meles 是一款信用卡大小的单板计算机（SBC）（也就是我们常说的开发板），基于 TH1520 芯片构建.

## 硬件参数介绍
![Meles硬件参数示意图](https://pic1.zhimg.com/80/v2-e144ffbc0b7b693cf4d1722660e0721c_720w.webp)

其中数字点对应介绍如下图
![img](https://pic4.zhimg.com/80/v2-dcdbde16f6c7a54004f639bb8cf1f767_720w.webp)

![v1.2](https://pic3.zhimg.com/80/v2-decd3f82cae4633a2a3cb591f5d9c176_720w.webp)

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

Meles内存规格为LPDDR4x 4266MT/s，提供4GB/8GB/16GB三个内存大小的版本选择。

### 网络

Meles提供千兆以太网端口。从测试结果来看，最大带宽至少为930Mbits/sec。

### Micro SD Card接口[]

Micro SD 卡接口引脚定义如下所示。
![image](https://github.com/user-attachments/assets/1e7f6c69-f9a5-45d1-a7bc-edd994662776)

### eMMC接口[^2]

高性能eMMC模块是Meles系统存储的最佳选择。目前Meles提供 8GB/16GB/32GB/64GB/128GB的eMMC模块。

eMMC插座引脚定义如下所示。
![image-20240710161429639](https://github.com/user-attachments/assets/48ae24af-a2ba-4bd0-a99a-d707b493ae6d)

### USB 接口

Meles有四个USB-A连接器。所有都是USB 3.0规格。它可以支持任何通用的USB电脑键盘和鼠标。它还可以与USB存储器、USB到MIDI转换器以及几乎任何其他具有USB功能的设备/组件一起使用。

### HDMI接口[^3]

Meles配备了一个HDMI连接器。支持的最大分辨率为 4k@60Hz，任何HDMI显示器都可以作为Meles的显示器。
 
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

#### USB转TTL串口模块[](https://milkv.io/zh/docs/meles/getting-started/setup#usb-转-ttl-串口模块)

USB串口模块的引脚定义如下：

给出常见的两种种串口模块示意图

![image-20240717222143135](https://github.com/user-attachments/assets/95ac170b-237b-47a6-a5fa-002ef5344b88)

根据下表连接USB串口模块和Meles，不要连接红线

| Milk-V Meles |<--->|USB串口模块|
|-----|----| -----|
| GND(pin6) |<--->| 黑线 |
| TX(pin8) |<--->| 白线 |
| RX(pin10) |<--->| 绿线 |

该串口模块已经集成了四种引脚，相对来说，使用简单。此外还有一种串口模块
![image-20240717222348160](https://github.com/user-attachments/assets/8255b679-76ce-4fba-9f47-ce9181172c3c)

此模块有8个引脚，此处只需要记住3种即可：tx\rx\gnd.

注意该模块没有集成线路，需要开发者通过杜邦线将串口模块与开发板相连。

![57363fbb9299ba8695e826af25a2aaec(1](https://github.com/user-attachments/assets/9cdb6824-9717-417a-b509-7096e514d57c)


烧录有两种形式，eMMC口烧录和SD卡烧录。

### SD卡烧录

#### 前期准备

- Meles 和电源适配器--此处建议使用电脑电源
- 带有 Bootloader 的 SPI Nor Flash，并焊接在开发板上
- 大于16GB，等级 class10 或更高的 MicroSD 卡、读卡器
- 运行 Windows、Linux 或 MacOS 的PC/笔记本电脑

**以下过程以Windows电脑作为平台示范：**

#### 安装烧录工具

从Balena官网获取烧录工具BalenaEtcher，https://etcher.balena.io/
![img](https://pic3.zhimg.com/80/v2-f07423aaaaf77893ee689170d013c8b2_720w.webp)

从GitHub获取解压工具7-Zip，https://github.com/mcmilk/7-Zip

#### 下载镜像

从以下链接下载 Meles 的系统镜像， https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/sdcard-meles-20240601_180943.img.zst

读卡器读卡

![img](https://pic3.zhimg.com/80/v2-da6128ffff70de2b48a3bdcd1f613d4a_720w.webp)

![img](https://pic1.zhimg.com/80/v2-ced8f4d805e60a503691f4abb65b8678_720w.webp)

![img](https://pic1.zhimg.com/80/v2-9b1db9948ea787b8c1f028f104ecdc48_720w.webp)

将SD卡插入Melses

![img](https://pic1.zhimg.com/80/v2-7c89bc5cd88e6d775638bb96d8aa1584_720w.webp)

插上type C电源线&接上HDMI线

![img](https://pic2.zhimg.com/80/v2-cdb6c3fec4953054250676beac25e329_720w.webp)

烧录成功后显示 "烧录完成!"。现在已经成功地将镜像安装到 MicroSD 卡中。

#### 点亮

![img](https://pic1.zhimg.com/80/v2-72d6c67dfc196c28b2b38ed52b1e8ac8_720w.webp)

### 安装镜像到 SPI Nor Flash



Meles 开发板上有一个 SPI nor Flash[^8]。它被用来存放 Bootloader[^9]，以实现引导系统启动和 SoC 下载模式，Soc 本身不支持 从 Micro SD 卡或 USB 等其他储存介质启动。

**前提**：当更换了全新的 SPI Nor Flash 或者固件损坏时，此时可能需要为其烧写镜像，这时可以采用串口的方式烧录。

#### 通过串口为 SPI Nor Flash 烧写镜像

必要准备

- Meles 和电源适配器--此处建议采用笔记本电源
- Meles 的 Bootloader
- 镜像烧录软件
- USB to TTL 串口模块[^10]
- 安装有 Ubuntu 的电脑--该wiki基于Ubuntu24.04

安装 yoctools

` sudo pip install yoctools -U`

检查软件版本

`$ yoc --version`

此时报错：
![img](https://pic1.zhimg.com/80/v2-1787d69f5e6f1deec874eb0ac55a85fa_720w.png?source=d16d100b)


#### 改用虚拟环境

目前如果参考官方教程，会出现一个情况：因为 Ubuntu 24.04 LTS 等最新的系统默认是 Python 3.12，而在安装 yoctools 的时候，会带起来 SCons 这个 python module 依赖，但 SCons 使用的 imp 在 Python 3.12 被 deprecated 了: https://stackoverflow.com/questions/77401730/modulenotfounderror-no-module-named-imp

所以需要手动起来一个 Python 3.11 的环境。

Ubuntu 24.04 LTS 下可以使用 Deadsnakes PPA: https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11

```
下载烧录软件

` wget https://github.com/milkv-meles/thead-bin/raw/main/image-writer/iw-single-line.bin`

下载镜像--对应官方镜像资料：[[20240601](https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/)]

8g版meles对应镜像

`wget https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/u-boot-with-spl-meles.bin`

4g版meles对应镜像

`wget https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/u-boot-with-spl-meles-4g.bin`

下载zero镜像

`wget https://github.com/milkv-meles/thead-bin/raw/main/image-writer/zero-1m.img`

#### 将 Bootloader 写入 SPI Nor Flash

##### 步骤 1： 使用 cct 工具检查可用设备

下载cct工具

`sudo apt install cct`

此时需要考虑cct的具体安装位置，采用`whereis cct`进行查询

运行下列命令，/dev/ttyUSB0 是 USB 串口模块在电脑上的对应设备文件。

`sudo cct list -u /dev/ttyUSB0`

需要注意：cct的路径需要事先查询，其次/dev/ttyUSB0只是常规的对应设备名称，并不是标准情况，需要具体查询。

查询方式：

`ls /dev/tty*`

![img](https://pica.zhimg.com/80/v2-7dbc8a559ca3c343ce7020e109c3c5b0_720w.png?source=d16d100b)

可以通过插拔串口模块，确定对应的设备名称。

![image-20240717221321273](https://github.com/user-attachments/assets/d18c516c-2f38-4ffa-b1a3-0507d54ebacb)

此处输出的日志 （1）“Wait ......” 代表 cct 程序正在等待 Meles 响应，而 Meles 只会在进入到下载模式的瞬间相应。

不要关闭终端，并忽略打印的日志并直接前往步骤 2。

##### 步骤 2: 启动 Meles 到下载模式

- Meles 关机并下电
- 将 USB to TTL 串口模块连接到 Meles 调试接口
- 按住下载按钮
- 插入电源适配器让 Meles 上电
- 松开下载按钮
- 检查设备

此时（2）代表打印的存储器列表。

##### 步骤 3: 将镜像烧录软件下载到 SRAM

![image](https://github.com/user-attachments/assets/19806097-289c-4b25-a360-a7fb2aeece4c)

##### 步骤 4: 下载 Bootloader 到 SPI Nor Flash
下载 bootloader 到 8GB Meles。
![image](https://github.com/user-attachments/assets/7b653af8-6ad8-4a88-ac44-fa0ba562a9e3)

##### 步骤 5: Meles 重新上电
Meles 重新上电后，蓝色 LED 应为常亮状态。


### 通过 Fastboot 为 SPI Nor Flash 烧写镜像
若 SPI Nor Flash 中存在可用的固件，且 Meles 安装有 eMMC 模块，在 Soc 进入下载模式时，可以通过 Fastboot 的方式烧录镜像。

因为 TH1520 芯片没有在 Windows 下的驱动程序，以下步骤均需要在 Ubuntu 系统下执行。

#### 下载镜像和工具
首先，您需要执行以下命令以安装 fastboot 实用程序
```
sudo apt-get install android-tools-adb
sudo apt-get install fastboot
```
另外，您需要准备刷写使用的镜像文件。若您的开发板是 8GB 版本，则您需要下载 u-boot-with-spl-meles.bin。若您的开发板是 4GB 版本，则下载 u-boot-with-spl-meles-4g.bin。这些文件可以在[官方镜像](https://milkv.io/zh/docs/meles/resources-download/image)章节找到。

写入镜像
步骤 1: 启动 Meles 到下载模式
Meles 关机并下电
按住下载按钮
插入 Type C 数据线让 Meles 上电
松开下载按钮
在 PC 端键入以下命令来查看设备:

 `lsusb | grep T-HEAD`
`sudo fastboot devices`
![image](https://github.com/user-attachments/assets/d50aeb40-4904-4528-9462-a381240fe3aa)
此时显示`????`为正常现象

步骤 2: 写入镜像
进入存放镜像文件的目录，执行下面的命令开始刷写：
```
fastboot flash ram u-boot-with-spl.bin
fastboot reboot
```
#这里等待 3-5 秒让开发板重启
`fastboot flash uboot u-boot-with-spl.bin`

步骤 3: Meles 重新上电
Meles 重新上电后，若系统正常，蓝色 LED 应为常亮状态。


### eMMC镜像烧录
前文介绍过SD卡烧录镜像，现在介绍吧如何烧录eMMC镜像。
#### 必要准备
Meles 和 Type C 数据线
带有 Bootloader 的 SPI Nor Flash，并焊接在开发板上
大于 16GB 的 eMMC 模块
运行 Ubuntu 的PC/笔记本电脑/虚拟机--本文
在开始刷写前，请您确保 SPI Nor Flash 中刷入了正确的固件。如果您不知道如何向 SPI Nor Flash 刷写固件，请您参考前文[安装镜像到 SPI Nor Flash]章节。

#### 下载镜像和工具
在向 eMMC 刷入镜像以前，您需要准备 fastboot 实用工具和相应的镜像文件。

在 Ubuntu 操作系统中执行以下命令来安装 fastboot
具体步骤在 前文[安装镜像到 SPI Nor Flash]章节已经介绍。
sudo apt-get install android-tools-adb
sudo apt-get install fastboot

另外您需要下载以下的镜像文件

u-boot-with-spl-meles.bin 或 u-boot-with-spl-meles-4g.bin
boot-meles-xxxx_xxxx.ext4
root-meles-xxxx_xxxx.ext4
下载安装zstd，然后解压两个.ex4文件。

其中第一项 u-boot 镜像需要根据您的开发板版本选择，若您的开发板是 8GB 版本，则您需要下载 u-boot-with-spl-meles.bin。若您的开发板是 4GB 版本，则下载 u-boot-with-spl-meles-4g.bin。这些文件可以在[官方镜像](https://milkv.io/zh/docs/meles/resources-download/image)章节找到。

#### 写入镜像
首先将 eMMC 卡插入 Meles 背面的插槽。
![image](https://github.com/user-attachments/assets/a6b3af70-8cf4-4ad4-9f9c-9eec99968f49)

#### 开始烧录
- 按住 Meles 下载按钮
- 拔插一次 Type-C 数据线
- 松开下载按钮
![image](https://github.com/user-attachments/assets/9aba3ee3-12a6-4b4f-a64b-bea13b394ee6)


按住 Meles 下载按钮
拔插一次 Type-C 数据线
松开下载按钮

## RevyOS 

Meles RevyOS 是一个易于使用的桌面系统。在使用 Meles RevyOS 时，您会发现它在音频、视频、互联网、BT、AI等方面表现良好。

RevyOS 是一个基于Linux的操作系统，它以提供高度定制化和用户友好的体验为目标。RevyOS 旨在为用户带来一个既稳定又易于使用的系统，同时保持开源社区的开放性和灵活性。以下是RevyOS的一些特点：

1. **开源和免费**：作为一个基于Linux的操作系统，RevyOS是完全开源的，这意味着用户可以自由地使用、修改和分发它。
2. **定制化**：RevyOS允许用户根据自己的需求定制操作系统，包括界面、功能和性能设置。
3. **用户友好**：尽管提供了高度的定制性，RevyOS也注重用户体验，使得即使是初学者也能容易上手。
4. **安全性**：Linux内核以其稳定性和安全性而闻名，RevyOS继承了这些特性，并可能进一步强化安全措施。
5. **社区支持**：作为开源项目，RevyOS拥有一个活跃的社区，用户可以从中获得帮助和支持。
6. **多平台支持**：RevyOS可能支持多种硬件平台，从而允许用户在不同的设备上使用它。
7. **持续更新**：作为一个活跃的项目，RevyOS会定期接收更新，包括安全补丁、新功能和性能改进。

### 登录

- User Name: **debian**
- password : **debian**

![img](https://pic3.zhimg.com/80/v2-ad2f8c9626fe1f8ed2ee8d39bfab3b32_720w.webp)

**当前版本** revyos-meles 5.10.113

![img](https://pic1.zhimg.com/80/v2-2154df48aa06bc1584c49f9708efeb18_720w.webp)

**注意**：reboot命令效果暂时无法体现(长达5分钟时间没有看到重启)

### 网络连接

首先连接网线到 Meles 的网口

- 当未连接网线时检查网络状态

![ethernet-disconnect](https://milkv.io/zh/assets/images/ethernet-disconnect-3f7560b51836ceb9f7f4c3fdb5b25e1b.webp)

当连接网线时检查网络状态

![ethernet-connect](https://milkv.io/zh/assets/images/ethernet-connect-eadf665dd36fa24a38fec6b9e5970eda.webp)

### WiFi连接

- 单击右上角的图标以查看无线网络

![image-20240711153136645](https://github.com/user-attachments/assets/cc2851f8-14bd-4ff3-a7fb-090fbb372be3)


点击连接

![image-20240711154112992](https://github.com/user-attachments/assets/97665500-848f-4583-9114-94e8b0f22a75)


选择“Available networks”，选中所需要的连接的WiFi。输入密码

![image-20240711152752104](https://github.com/user-attachments/assets/696b5a9b-7afc-4c52-a76d-69c159552f9c)

![image-20240711153000881](https://github.com/user-attachments/assets/dbfb8ac8-05e1-4f3d-8787-21fd6d2c2ca2)

### 蓝牙连接

蓝牙链接

首先需要通过在命令行中输入以下命令来启用蓝牙。

- 需要以 **`root`** 权限执行。
- 输入 **`vim bt_enable.sh`** 命令来打开 vim 编辑器。
- 参考[[RevyOS | Milk-V (milkv.io)]

![img](https://pic1.zhimg.com/80/v2-588e52cb433120c6a9ede022e825d4f4_720w.webp)

编写一个脚本
`vim bt_enable.sh`
脚本内容
```text
echo 509 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio509/direction
echo 0 > /sys/class/gpio/gpio509/value
sleep 2
echo 1 > /sys/class/gpio/gpio509/value
sleep 1

brcm_patchram_plus --enable_hci --no2bytes --tosleep 200000 --baudrate 115200 --patchram  /lib/firmware/brcm/BCM4345C5.hcd /dev/ttyS4 &
```

给文件添加权限

```text
chmod +x bt_enable.sh
```

执行脚本，此时报错（于2024.7.7）

![img](https://pic4.zhimg.com/80/v2-777022837dd761a586ee3ba069cc6e37_720w.webp)

其中第一个错误是重复执行了脚本，重启即可。

第二个报错暂未解决。

**解决办法**：

**前提：当前revyos版本**5.10.113

引入新的brcm_patchram_plus

[[brcm_patchram_plus](file:///F:/%5Cweixin%5CWeChat%20Files%5Cwxid_ovklqsu438xr21%5CFileStorage%5CFile%5C2024-07%5Cbrcm_patchram_plus)](F:\weixin\WeChat Files\wxid_ovklqsu438xr21\FileStorage\File\2024-07\brcm_patchram_plus)

对其赋予权限，并执行

```sudo apt update
sudo apt upgrade

chmod +x brcm_patchram_plus 
./brcm_patchram_plus
```

修改原脚本

```
echo 445 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio445/direction
echo 0 > /sys/class/gpio/gpio445/value
sleep 2
echo 1 > /sys/class/gpio/gpio445/value
sleep 1

/home/debian/brcm_patchram_plus --enable_hci --no2bytes --tosleep 200000 --baudrate 115200 --patchram  /lib/firmware/brcm/BCM4345C5.hcd /dev/ttyS4 &
```
相比较于原wiki中的脚本内容，将原来的509改为了445，同时brcm_patchram_plus添加了执行路径

![image-20240711230708359](https://github.com/user-attachments/assets/d995222d-3983-40ec-8d28-d7a20365eeb5)

![image-20240711230730292](https://github.com/user-attachments/assets/34c6e825-0ae4-4fc0-9f2b-9b394b4a1544)

![image-20240711230854947](https://github.com/user-attachments/assets/51d6f1ae-a238-4cfd-a4ab-8bec2569580a)

![image-20240711231031596](https://github.com/user-attachments/assets/2fd8b77b-cf3b-485c-ad5f-ab46b9113a9b)


#### ssh连接

考虑到可能存在只有一套键鼠设备，或者想利用Windows进行更好的资料查询时，考虑使用ssh远程连接Meles。

#### 查看ssh服务的状态

```text
sudo service ssh status
```

![img](https://pic1.zhimg.com/80/v2-ad888bc45fa0e4c88a81a1a9302a8c64_720w.webp)


输入以下命令连接ssh

```text
ssh [username]@[IP address]
```

这里是“ssh debian@开发板的ip地址”（在终端输入 ip addr查看）


![img](https://pic2.zhimg.com/80/v2-1c29836c44a889b7fadd6c32c3bbd6ed_720w.webp)


**注意**

SSH 是默认安装的。

如果未安装 SSH 服务，可以使用以下命令进行安装：

```
sudo apt-get update
sudo apt-get install ssh
```

如果 SSH 服务未启动或运行异常，请运行以下命令重新启动它：

```
sudo service sshd restart
```
### VNC连接

#### 安装vnc

#### 

```text
sudo apt update
sudo apt install x11vnc -y
```

验证安装

```text
x11vnc
```

成功显示

![img](https://pic3.zhimg.com/80/v2-df7668ae7d0b051b2a627ebd1f6414d2_720w.webp)

#### 设置开机启动

#### 编写脚本

```abap
vim ~/vnc_startup.sh
Meles目前自带vim
```

#### 脚本内容

```text
while true
do
x11vnc
done
```

输入“：wq”保存退出

#### 给文件添加权限

```text
chmod +x ~/vnc_startup.sh
```

#### 设置开机自启

右键：application - settings - session and startup

![img](https://pic4.zhimg.com/80/v2-01997ad1c29d81537dd08f2a0e894aeb_720w.webp)

在页面的 application autostart 项添加 vnc 启动任务，**任务命令填写`/home/debian/vnc_startup.sh`**

![img](https://pic4.zhimg.com/80/v2-8db0941ee63d4e59022a1eb853580a3b_720w.webp)

![img](https://pic4.zhimg.com/80/v2-af3dca08ca73504e25fba714fd3d62b3_720w.webp)

设置自动登录，可以避免每次开机通电都需要输入账号密码

#### 编辑配置文件

```text
sudo vim  /etc/lightdm/lightdm.conf
```

编辑 `autologin-user=` 和 `autologin-in-background=false` 两行。

取消注释，内容更改为

```text
autologin-user=debian
autologin-in-background=True
```

![img](https://pic2.zhimg.com/80/v2-3b0533b7539ffc55ac96cc58da6501c1_720w.webp)


保存退出。


重启

#### vnc客户端安装

现在在windows机器上安装vnc客户端

[[https://vnc-viewer.en.softonic.com/download](https://link.zhihu.com/?target=https%3A//vnc-viewer.en.softonic.com/download)](https://link.zhihu.com/?target=https%3A//vnc-viewer.en.softonic.com/download)

Meles启动后，在其终端查询ip，查询命令

```text
ip addr
```

![img](https://pic2.zhimg.com/80/v2-b2f09a17d0b2967517b0eb958c7d2a29_720w.webp)


启动vnc客户端，设置链接

![img](https://pic4.zhimg.com/80/v2-e3d08a5dd0546c7a1b2953cc932a9ffb_720w.webp)

截图体验

Deepin Scrot 是基于终端的一个较新的截图工具。一般自带于 Linux 发行版中。如果需要自行安装，可以执行以下命令

```text
sudo apt-get install scrot
```

注意scrot必须基于桌面终端下载，不能基于ssh远程终端下载，否则：
![img](https://pic2.zhimg.com/80/v2-58b916efeab8e9ce5cdcd6bab3966641_720w.webp)

截屏

获取整个屏幕的截图：

```text
scrot myimage.png
```

![img](https://pic2.zhimg.com/80/v2-813890f477744a1d6193a58156c48415_720w.webp)

获取屏幕某一区域的截图：

```text
scrot -s myimage.png
```
![img](https://pic3.zhimg.com/80/v2-4f4dd87353219bd38a979fc77e592de6_720w.webp)

此时用鼠标拖拽截图会显示拖拽过程的阴影，效果不佳。

### 浏览器体验

#### Chromium体验

![image-20240711161649238](C:\Users\96232\AppData\Roaming\Typora\typora-user-images\image-20240711161649238.png)

Meles内置了Chromium浏览器

##### cn.bing

![image-20240711162140849](https://github.com/user-attachments/assets/464f3079-fd68-4e14-b973-914e5c657724)

在线视频
![image-20240711164404621](https://github.com/user-attachments/assets/7d8d713e-25e7-4192-bfeb-f78383d491e5)


##### nginx体验

###### 安装nginx

```text
sudo apt-get install nginx
```

![img](https://pic3.zhimg.com/80/v2-c4c39dfff3edce6c7fb82b3c09da6362_720w.webp)


###### 编写html

```text
vim /var/www/html/index.nginx-debian.html
```

![img](https://pic1.zhimg.com/80/v2-f679268c833d06e73eca96ac725946ac_720w.webp)

###### 查看开发板的ip

```text
ip addr
```

###### 在浏览器输入IP

![image-20240711202059808](https://github.com/user-attachments/assets/5a148412-4d36-4a2e-804c-afd1ab288a9f)


#### Firefox体验

##### 安装

```text
sudo apt-get install firefox
```

![img](https://pic3.zhimg.com/80/v2-a5437eef952c91d8ffa4bc6cd73bc07a_720w.webp)

设置快捷方式
![image-20240711205023797](https://github.com/user-attachments/assets/5c50632b-41d8-4a1a-9492-b45a2a06a3a1)


![image-20240711205104533](https://github.com/user-attachments/assets/ae716d49-93f3-48f8-aebb-694028b8145d)

![image-20240711210810883](https://github.com/user-attachments/assets/f7cf4aff-3217-45f1-a73f-4c5a5067b227)

### hunderbird体验

安装

```
sudo apt-get install thunderbird
```
![image-20240711211155498](https://github.com/user-attachments/assets/97b68d98-8ddb-4c8a-9c2c-3aa22817bb49)


![image-20240711211255665](https://github.com/user-attachments/assets/77319455-f243-4883-a132-27795c111037)


## 开发者体验

#### python体验

![image-20240711211644177](https://github.com/user-attachments/assets/fd4eb777-0e83-46e8-9124-47fb9ea8d17a)

如果需要安装Python包，则使用：`sudo apt install python3-XXX` 

比如安装pyserial包：`sudo apt install python3-serial` 即可


#### C/C++体验

##### 编译一个“Hello world”

###### 安装gcc/g++

```text
sudo apt update
sudo apt install gcc
sudo apt install g++
```

![img](https://pic1.zhimg.com/80/v2-4c35ea33082686026eaaae721dbb219c_720w.webp)

###### 测试一段c代码

```text
#include <stdio.h>

int main()
{
        printf("hello, world\n");
        return 0;
}
```

###### 编译执行

```text
gcc -g hello.c -o hello
./hello
```

![img](https://pic1.zhimg.com/80/v2-f43b315c8acedd1a3dc8af1c0315a998_720w.webp)

###### 测试C++代码

###### hello.cpp

```text
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello, World!\n";
    return 0;
}
```

###### 编译执行

```text
g++ -g hello.cpp -o hello
./hello 
```

![img](https://pic3.zhimg.com/80/v2-8be144225c0835687c70e7889333a05a_720w.webp)

## openMPI体验

### 前言

OpenMPI是一个开源的消息传递接口（Message Passing Interface，MPI）的实现，用于并行计算。它允许多个计算节点之间进行通信和数据交换，从而实现分布式计算。这里介绍OpenMPI的安装和基本使用。安装是后续的分子对接虚拟筛选以及分子动力学研究的准备工作。

OpenMPI（Open Message Passing Interface）是一个开源的并行计算库，用于在集群计算环境中进行并行计算。它采用消息传递编程模型，可以在多个计算节点之间进行高效的数据通信和同步操作。

OpenMPI支持多种并行计算的应用场景，包括科学计算、机器学习、数据分析等。它提供了一组丰富的函数接口，可以实现进程间的消息传递和同步操作。用户可以通过调用这些函数来编写并行程序，利用集群中的多个计算节点进行并行计算。

OpenMPI的设计目标是提供一个高性能、可扩展、可移植的并行计算库。它可以在各种操作系统和硬件平台上运行，并具有良好的可移植性。OpenMPI支持多种传输协议，包括TCP/IP、InfiniBand、Myrinet等，可以适应不同的网络环境。

OpenMPI还提供了一些高级功能，如动态进程管理、进程互操作等。动态进程管理允许用户在运行时动态添加或删除计算节点，从而实现动态扩展计算资源。进程互操作允许不同的并行计算库之间进行互操作，实现资源共享和任务协同。

总之，OpenMPI是一个功能强大的并行计算库，可以帮助用户更好地利用集群计算资源进行并行计算。它是科学计算和大规模数据处理领域的重要工具，被广泛应用于各种科学研究和工程实践中。

OpenMPI官网：[[https://www.open-mpi.org](https://link.zhihu.com/?target=https%3A//www.open-mpi.org)](https://link.zhihu.com/?target=https%3A//www.open-mpi.org)



### 1、下载OpenMPI

```text
wget https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.5.tar.gz
```

### 2、解压

```text
tar -xzvf openmpi-4.1.5.tar.gz
```

### 3、构建

```text
./configure --enable-mpi-cxx
//--enable-mpi-cxx 指定可以编译c++
//考虑到后续涉及的sudo权限问题，可以添加 ./configure --prefix=/home/ubuntu/bins/nginx 类似这种，不要指定到/usr/local/share
```

### 4、编译源码&安装

```text
cd openmpi-4.1.5  
make -j32  //32对应你想使用的线程数
sudo make install  //如果在3中指定了路径，可以考虑不加sudo
```

### 5、查看openMPI是否安装成功

```text
mpicc --version
```

结果提示libopen-pal出现错误：

![img](https://pic4.zhimg.com/80/v2-f6b66a855d805002186b82db9330a657_720w.webp)

安装libopen-pal

```text
sudo apt install libopenblas-dev
//测试
mpicc --version
mpirun --version
```

![img](https://pic1.zhimg.com/80/v2-dd58fce3034ab47d2098d20767d92dcc_720w.webp)

OpenMPI提供了不少的示例代码供我们测试，涵盖了C、C++。

![img](https://pic1.zhimg.com/80/v2-d8e5ddf9f121ce57beb4575787e0ed70_720w.webp)

### 6、编译 “example”下所有的例子

```text
make -j32
```

![img](https://pic2.zhimg.com/80/v2-e28b0fe1f4074ba1fdbf0c32ce4e3825_720w.webp)

### 7、编译

mpirun [[1\]](https://zhuanlan.zhihu.com/p/706615536#ref_1)

```text
mpicc ring_c.c -o ring_c
mpirun -np 16 ring_c
```

此时报错

![img](https://pic3.zhimg.com/80/v2-38cc5f7e381faa924e2f3ccb181fa99a_720w.webp)



```text
mpirun --oversubscribe -np 16 ring_c
```

![img](https://pic2.zhimg.com/80/v2-3f37b96c5fd6ca182ae8a5ac1a135f39_720w.webp)

### 8、尝试编译c++程序

```text
mpicxx ring_cxx.cc -o ring_cxx
examples$ mpirun --oversubscribe -np 16 ring_cxx
```

![img](https://pic3.zhimg.com/80/v2-6b7e46e6dfb403b5af0790004d7d9d8e_720w.webp)

## WPS体验

### 下载编译box64

```
git clone https://github.com/ptitSeb/box64
cd box64
mkdir build

cd build 

cmake .. -D RV64=1 -D CMAKE_BUILD_TYPE=RelWithDebInfo
make -j4  
sudo make install
sudo systemctl restart systemd-binfmt
```
缺少cmake

![image-20240712143304681](https://github.com/user-attachments/assets/09e30b39-91ee-47af-934c-92df9255cd78)

执行完`make -j4`

此处会卡一阵时间，需要耐心等待。

![image-20240712151158225](https://github.com/user-attachments/assets/503a86ad-b8c6-405a-9d85-3e3bbb046553)

### 安装wps包

从wins拷贝wps（此处是后期补充完整的wps）

 [[wps.zip](file:///F:/%5Cmilk-v%5Cwps.zip)](F:\milk-v\wps.zip) 

解压
```
unzip  wps.zip
```
### 执行

进入/opt目录下

#### wpp

`box64 /home/debian/kingsoft/wps-office/office6/wpp`

其中wps 是 word，wpp 是 ppt，et 是 excel。在这里要注意路径

如果使用ssh，会卡在

![image-20240712162913565](https://github.com/user-attachments/assets/632238c6-bdbd-4f55-998a-95cd21303b52)

使用vnc，则
![image-20240712170400608](https://github.com/user-attachments/assets/a3fea468-ddcd-4c65-9721-d58f978b24b5)

![image-20240712163259643](https://github.com/user-attachments/assets/e13af03e-7249-4501-93dd-52760fc017d6)

![image-20240712164810047](https://github.com/user-attachments/assets/f120b6b4-9089-4feb-8426-763f89b5edf3)

![image-20240712164918903](https://github.com/user-attachments/assets/071833d1-c647-4e88-9bd9-6c8147453903)

#### wps

`box64 /home/debian/kingsoft/wps-office/office6/wps`

![image-20240712165654126](https://github.com/user-attachments/assets/65039566-3456-4143-ac0c-4362dbfe67f6)

#### et

`box64 /home/debian/kingsoft/wps-office/office6/et`

![image-20240712170400608](https://github.com/user-attachments/assets/56285c01-e2fd-4044-9a3e-cb16ae4d5d07)












