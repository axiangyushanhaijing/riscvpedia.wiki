# 编译运行BiShengJDK
* 安装基础软件
```
 sudo apt-get install libx11-dev libxext-dev libxrender-dev libxrandr-dev libxtst-dev libxt-dev zip gcc g++ make libcups2-dev libfontconfig1-dev \
 libasound2-dev autoconf xz.utils
```

* 下载bootJDK

可以直接下载riscv64的jdk11作为bootjdk：[riscv64-jdk11](https://builds.shipilev.net/openjdk-jdk11-riscv/)

`wget https://builds.shipilev.net/openjdk-jdk11-riscv/openjdk-jdk11-riscv-linux-riscv64-server.tar.xz`


* 解压

`tar -xf xxx.tar.xz`

* clone bishengJDK源码

`git clone -b risc-v https://gitee.com/openeuler/bishengjdk-11.git`


* 编译
```
 bash ./configure --disable-warnings-as-errors CC=/usr/bin/gcc CXX=/usr/bin/g++ \
 --openjdk-target=riscv64-unknown-linux-gnu \
 --with-boot-jdk=/home/debian/Desktop/jdk
```

耗时较久,最终耗时86min。

![time-jdk](https://github.com/user-attachments/assets/5152568e-1dfd-40ca-a06c-46cfeed29118)

* 执行
```
cd /home/debian/Desktop/openjdk/bishengjdk-11/build/linux-riscv64-normal-server-release/jdk/bin
./java -version
```


![Java-version](https://github.com/user-attachments/assets/67559c88-24a5-47d0-98fa-ee2646ce9768)
