# RevyOS 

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


### 点击连接

![image-20240711154112992](https://github.com/user-attachments/assets/97665500-848f-4583-9114-94e8b0f22a75)


选择“Available networks”，选中所需要的连接的WiFi。输入密码

![image-20240711152752104](https://github.com/user-attachments/assets/696b5a9b-7afc-4c52-a76d-69c159552f9c)

![image-20240711153000881](https://github.com/user-attachments/assets/dbfb8ac8-05e1-4f3d-8787-21fd6d2c2ca2)

### 蓝牙连接

#### 启用蓝牙

首先需要通过在命令行中输入以下命令来启用蓝牙。

- 需要以 **`root`** 权限执行。
- 输入 **`vim bt_enable.sh`** 命令来打开 vim 编辑器。
- 参考[[RevyOS | Milk-V (milkv.io)]

![img](https://pic1.zhimg.com/80/v2-588e52cb433120c6a9ede022e825d4f4_720w.webp)

#### 编写脚本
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

#### 给文件添加权限

```text
chmod +x bt_enable.sh
```

执行脚本，此时报错（于2024.7.7）

![img](https://pic4.zhimg.com/80/v2-777022837dd761a586ee3ba069cc6e37_720w.webp)

其中第一个错误是重复执行了脚本，重启即可。

第二个报错暂未解决。

#### 解决办法：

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


### ssh连接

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

### 截图体验

Deepin Scrot 是基于终端的一个较新的截图工具。一般自带于 Linux 发行版中。如果需要自行安装，可以执行以下命令

```text
sudo apt-get install scrot
```

注意scrot必须基于桌面终端下载，不能基于ssh远程终端下载，否则：

![img](https://pic2.zhimg.com/80/v2-58b916efeab8e9ce5cdcd6bab3966641_720w.webp)

#### 截屏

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


![image-20240711161649238](https://github.com/user-attachments/assets/c246df9f-0ed9-4bc3-8bd2-661a5a9c406c)

Meles内置了Chromium浏览器

#### cn.bing

![image-20240711162140849](https://github.com/user-attachments/assets/464f3079-fd68-4e14-b973-914e5c657724)

#### 在线视频
![image-20240711164404621](https://github.com/user-attachments/assets/7d8d713e-25e7-4192-bfeb-f78383d491e5)


#### nginx体验

##### 安装nginx

```text
sudo apt-get install nginx
```

![img](https://pic3.zhimg.com/80/v2-c4c39dfff3edce6c7fb82b3c09da6362_720w.webp)


##### 编写html

```text
vim /var/www/html/index.nginx-debian.html
```

![img](https://pic1.zhimg.com/80/v2-f679268c833d06e73eca96ac725946ac_720w.webp)

##### 查看开发板的ip

```text
ip addr
```

###### 在浏览器输入IP

![image-20240711202059808](https://github.com/user-attachments/assets/5a148412-4d36-4a2e-804c-afd1ab288a9f)


### Firefox体验

#### 安装

```text
sudo apt-get install firefox
```

![img](https://pic3.zhimg.com/80/v2-a5437eef952c91d8ffa4bc6cd73bc07a_720w.webp)

设置快捷方式

![image-20240711205023797](https://github.com/user-attachments/assets/5c50632b-41d8-4a1a-9492-b45a2a06a3a1)


![image-20240711205104533](https://github.com/user-attachments/assets/ae716d49-93f3-48f8-aebb-694028b8145d)

![image](https://github.com/user-attachments/assets/14a80e0c-832c-40f1-adb3-da3a89f78159)


### hunderbird体验

#### 安装

```
sudo apt-get install thunderbird
```
![image-20240711211155498](https://github.com/user-attachments/assets/97b68d98-8ddb-4c8a-9c2c-3aa22817bb49)


![image-20240711211255665](https://github.com/user-attachments/assets/77319455-f243-4883-a132-27795c111037)
