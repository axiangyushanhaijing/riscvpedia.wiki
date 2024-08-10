## 简介
ExCALIBUR测试套件中包含的Benchmark实际是BabelStream。BabelStream 是一个基准测试，用于测量读写容量内存的内存传输速率。 与其他内存带宽基准测试不同，它不包括连接设备的任何 PCIe 传输时间。与基于CPU的STREAM基准类似。

理想情况下，不同的编程模型不应该限制设备可达到的最优性能，目前BabelStream支持的编程模型有：OpenCL, CUDA, OpenACC, OpenMP 3 and 4.5, Kokkos, RAJA, SYCL。

这里我们仅测试了采用OpenMP的内存传输速率.

## 下载&编译
```
 git clone https://github.com/UoB-HPC/BabelStream.git
 cd BabelStream
 cmake -Bbuild -H. -DMODEL=omp
 cmake --build build
```
此时报错

![babelstream-error](https://github.com/user-attachments/assets/013fa4b4-fddf-48bd-af39-2de2d4a3053e)

### 解决

在 CMakeLists.txt中 
修改47行：
`set(DEFAULT_RELEASE_FLAGS -O3 -march=native)`
改为：
`set(DEFAULT_RELEASE_FLAGS -O3 -march=rv64gc)`

编译通过

## 执行
`./build/omp-stream`


## 执行结果
```
BabelStream
Version: 5.0
Implementation: OpenMP
Running kernels 100 times
Precision: double
Array size: 268.4 MB (=0.3 GB)
Total size: 805.3 MB (=0.8 GB)
Init: 0.412219 s (=1953.589518 MBytes/sec)
Read: 0.417579 s (=1928.514330 MBytes/sec)
Function    MBytes/sec  Min (sec)   Max         Average
Copy        8421.667    0.06375     0.07139     0.06451
Mul         8192.353    0.06553     0.07154     0.06610
Add         6192.935    0.13004     0.13920     0.13189
Triad       6027.466    0.13361     0.14082     0.13467
Dot         4006.236    0.13401     0.14595     0.13571
```