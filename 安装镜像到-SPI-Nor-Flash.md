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
#### 创建虚拟环境
也就是说，我们需要使用 /path/to/python3.11 来运行 python 3.11。开始我们的 venv 创建：
```
# 创建名为 yoctools 的虚拟环境
/path/to/python3.11 -m venv yoctools
# 进入虚拟环境
source yoctools/bin/activate
# 运行一下 python 看看版本是不是 3.11
# 退出虚拟环境
deactivate
```
#### 安装yoctools
在测试没有问题之后，我们开始安装 yoctools:
```
(yoctools) $ pip install yoctools -U
# 一些输出
(yoctools) $ yoc --version
2.0.82 
```

![yoctools](https://github.com/user-attachments/assets/5eaedc83-76de-4a33-ab14-3f9056ac6322)


#### 下载烧录软件

` wget https://github.com/milkv-meles/thead-bin/raw/main/image-writer/iw-single-line.bin`

#### 下载镜像--对应官方镜像资料：[[20240601](https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/)]

8g版meles对应镜像

`wget https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/u-boot-with-spl-meles.bin`

4g版meles对应镜像

`wget https://mirror.iscas.ac.cn/revyos/extra/images/meles/20240601/u-boot-with-spl-meles-4g.bin`

#### 下载zero镜像

`wget https://github.com/milkv-meles/thead-bin/raw/main/image-writer/zero-1m.img`

#### 将 Bootloader 写入 SPI Nor Flash

##### 步骤 1： 使用 cct 工具检查可用设备

#### 下载cct工具

`sudo apt install cct`

此时需要考虑cct的具体安装位置，采用`whereis cct`进行查询

运行下列命令，/dev/ttyUSB0 是 USB 串口模块在电脑上的对应设备文件。

`sudo cct list -u /dev/ttyUSB0`

**需要注意**：cct的路径需要事先查询，其次/dev/ttyUSB0只是常规的对应设备名称，并不是标准情况，需要具体查询。

查询方式：

`ls /dev/tty*`

![img](https://pica.zhimg.com/80/v2-7dbc8a559ca3c343ce7020e109c3c5b0_720w.png?source=d16d100b)

可以通过插拔串口模块，确定对应的设备名称。

##### 步骤 2: 启动 Meles 到下载模式

- Meles 关机并下电
- 将 USB to TTL 串口模块连接到 Meles 调试接口
- 按住下载按钮
- 插入电源适配器让 Meles 上电
- 松开下载按钮
- 检查设备


![image-20240717221321273](https://github.com/user-attachments/assets/d18c516c-2f38-4ffa-b1a3-0507d54ebacb)

此处输出的日志 （1）“Wait ......” 代表 cct 程序正在等待 Meles 响应，而 Meles 只会在进入到下载模式的瞬间相应。
此时（2）代表打印的存储器列表。

不要关闭终端，并忽略打印的日志并直接前往步骤 2。



##### 步骤 3: 将镜像烧录软件下载到 SRAM


![SARM](https://github.com/user-attachments/assets/841efdbd-33c5-4da5-9453-5fe8e82e21f3)

##### 步骤 4: 下载 Bootloader 到 SPI Nor Flash
下载 bootloader 到 8GB Meles。


![bootloader](https://github.com/user-attachments/assets/725d441c-0d25-471f-893c-0fc0280f941e)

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

### 写入镜像
#### 步骤 1: 启动 Meles 到下载模式
* Meles 关机并下电
* 按住下载按钮
* 插入 Type C 数据线让 Meles 上电
* 松开下载按钮
在 PC 端键入以下命令来查看设备:

 `lsusb | grep T-HEAD`
`sudo fastboot devices`

![image](https://github.com/user-attachments/assets/d50aeb40-4904-4528-9462-a381240fe3aa)
此时显示`????`为正常现象

#### 步骤 2: 写入镜像
进入存放镜像文件的目录，执行下面的命令开始刷写：
```
sudo fastboot flash ram u-boot-with-spl.bin
sudo fastboot reboot
```

![fastboot](https://github.com/user-attachments/assets/b39bc9d8-be22-4de0-bccf-1e8c82d9617b)


![reboot](https://github.com/user-attachments/assets/1ced5068-952d-4d1a-abbe-5a6829ddc88f)


**注意**：此处区别于官网wiki，在Linux PC下，需要加sudo，否则


![1c1741ad3903de2f5f1bcb64bd56583](https://github.com/user-attachments/assets/7c2b09bd-210d-4466-9278-9d0283a74f8e)


这里等待 3-5 秒让开发板重启

`sudo fastboot flash uboot u-boot-with-spl.bin`


![falsh-uboot](https://github.com/user-attachments/assets/c3711086-b2bb-4e82-bc14-f2908682c7a9)


#### 步骤 3: Meles 重新上电
Meles 重新上电后，若系统正常，蓝色 LED 应为常亮状态。