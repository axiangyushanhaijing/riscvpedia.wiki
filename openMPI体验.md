## openMPI体验

### 前言

OpenMPI是一个开源的消息传递接口（Message Passing Interface，MPI）的实现，用于并行计算。它允许多个计算节点之间进行通信和数据交换，从而实现分布式计算。这里介绍OpenMPI的安装和基本使用。安装是后续的分子对接虚拟筛选以及分子动力学研究的准备工作。

OpenMPI（Open Message Passing Interface）是一个开源的并行计算库，用于在集群计算环境中进行并行计算。它采用消息传递编程模型，可以在多个计算节点之间进行高效的数据通信和同步操作。

OpenMPI支持多种并行计算的应用场景，包括科学计算、机器学习、数据分析等。它提供了一组丰富的函数接口，可以实现进程间的消息传递和同步操作。用户可以通过调用这些函数来编写并行程序，利用集群中的多个计算节点进行并行计算。

OpenMPI的设计目标是提供一个高性能、可扩展、可移植的并行计算库。它可以在各种操作系统和硬件平台上运行，并具有良好的可移植性。OpenMPI支持多种传输协议，包括TCP/IP、InfiniBand、Myrinet等，可以适应不同的网络环境。

OpenMPI还提供了一些高级功能，如动态进程管理、进程互操作等。动态进程管理允许用户在运行时动态添加或删除计算节点，从而实现动态扩展计算资源。进程互操作允许不同的并行计算库之间进行互操作，实现资源共享和任务协同。

总之，OpenMPI是一个功能强大的并行计算库，可以帮助用户更好地利用集群计算资源进行并行计算。它是科学计算和大规模数据处理领域的重要工具，被广泛应用于各种科学研究和工程实践中。

OpenMPI官网：https://www.open-mpi.org

#### 当前环境

| time     | name   | version   |
| -------------- | ---------- | ---------- |
| 2024-08-11  | revyos    | 5.10.113      |
| 2024-08-11  |  mpicc     |   13.2.0    |
| 2024-08-11  |  mpirun     | 4.1.5  |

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