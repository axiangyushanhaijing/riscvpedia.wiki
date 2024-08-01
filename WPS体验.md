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

[wps.zip](https://github.com/axiangyushanhaijing/riscvpedia/tree/main/wps)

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