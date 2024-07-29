
### eMMC镜像烧录
前文介绍过SD卡烧录镜像，现在介绍吧如何烧录eMMC镜像。
#### 必要准备
Meles 和 Type C 数据线
带有 Bootloader 的 SPI Nor Flash，并焊接在开发板上
大于 16GB 的 eMMC 模块
运行 Ubuntu 的PC/笔记本电脑/虚拟机--本文使用Ubuntu的PC
在开始刷写前，请确保 SPI Nor Flash 中刷入了正确的固件。
如果不知道如何向 SPI Nor Flash 刷写固件，请参考前文[安装镜像到 SPI Nor Flash](https://github.com/axiangyushanhaijing/riscvpedia/wiki/%E5%AE%89%E8%A3%85%E9%95%9C%E5%83%8F%E5%88%B0-SPI-Nor-Flash)。

#### 下载镜像和工具
在向 eMMC 刷入镜像以前，您需要准备 fastboot 实用工具和相应的镜像文件。

在 Ubuntu 操作系统中执行以下命令来安装 fastboot
具体步骤在 前文[安装镜像到 SPI Nor Flash](https://github.com/axiangyushanhaijing/riscvpedia/wiki/%E5%AE%89%E8%A3%85%E9%95%9C%E5%83%8F%E5%88%B0-SPI-Nor-Flash)。
```
sudo apt-get install android-tools-adb
sudo apt-get install fastboot
```
另外您需要下载以下的镜像文件

`u-boot-with-spl-meles.bin` 或 `u-boot-with-spl-meles-4g.bin`

`boot-meles-xxxx_xxxx.ext4`

`root-meles-xxxx_xxxx.ext4`

下载安装zstd，然后解压两个.ex4文件。

```
sudo apt-get install zstd
zstd boot-meles-xxxx_xxxx.ext4
zstd root-meles-xxxx_xxxx.ext4
```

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



在 Ubuntu 键入以下命令来查看设备，正常情况下会有第二行的输出:
```
$ lsusb | grep T-HEAD
Bus 001 Device 045: ID 2345:7654 T-HEAD USB download gadget
```
这时键入 sudo fastboot devices 命令，返回 fastboot 设备号，证明可以开始烧录。
这部分操作可以参考 [安装镜像到 SPI Nor Flash](https://github.com/axiangyushanhaijing/riscvpedia/wiki/%E5%AE%89%E8%A3%85%E9%95%9C%E5%83%8F%E5%88%B0-SPI-Nor-Flash)

执行以下命令开始烧录，在执行时注意将 [] 中的文件名替换为您下载的文件名。

![image](https://github.com/user-attachments/assets/8bd5c2b2-2ae5-490e-91f1-61844736b409)

此处对应 [20240601镜像](https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/)

```
sudo fastboot flash ram [u-boot-with-spl-meles.bin]
#此处使用实际的.bin，切勿盲目copy wiki的命令
sudo fastboot reboot
#这里暂停 3-5 秒等待 Meles 重启
sudo fastboot flash boot [boot-meles-xxxx_xxxx.ext4]
sudo fastboot flash root [root-meles-xxxx_xxxx.ext4]
```
具体过程如下图
#### 成功显示

![emmc](https://github.com/user-attachments/assets/8da12e7b-f234-4f88-a3c2-1f218a7b8571)

![截图 2024-07-29 21-29-48](https://github.com/user-attachments/assets/d9f9a11b-1fb0-48b1-95ad-32577d29b8db)

