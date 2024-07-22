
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