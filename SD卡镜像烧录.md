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

