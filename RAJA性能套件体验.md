## 简介
RAJA 性能套件旨在探索 HPC 应用中基于循环的计算内核的性能。具体而言，它可用于评估和监控使用 RAJA C++ 性能可移植性抽象实现的内核的运行时性能，并将其与直接使用常见并行编程模型（例如 OpenMP 和 CUDA）实现的变体进行比较。

* 内核是一种独特的基于循环的计算，以多种变体（或实现）形式出现在套件中，每个变体执行相同的计算。
* 变体是套件中内核的一个实现或一组实现，它们共享相同的方法/抽象和编程模型，例如基线 OpenMP、RAJA OpenMP 等。
* 调优是套件中内核变体的特定实现，例如 gpu 块大小 128、gpu 块大小 256 等。
* Group 是 Suite 中内核的集合，因为它们来自相同的源，例如特定的基准测试套件，所以它们被组合在一起。

## 下载&编译
```
 git clone --recursive https://github.com/llnl/RAJAPerf.git
 cd RAJAPerf
 mkdir my-build
 cd my-build
 cmake ../
 make
```

## 构建OpenMP并行程序
```
 cmake -DENABLE_OPENMP=on ../
 make
```
## 运行

`./bin/raja-perf.exe`

生成RAJAPerf-timing-Average.csv、RAJAPerf-fom.csv 、RAJAPerf-kernels.csv 、 RAJAPerf-speedup-Average.csv 。

![image](https://github.com/user-attachments/assets/bd62af15-763a-4af6-b4ed-715dea3a0b4a)

### 结果


[RAJAPerf-timing-Average.csv](https://github.com/user-attachments/files/16568700/RAJAPerf-timing-Average.csv)

[RAJAPerf-speedup-Average.csv](https://github.com/user-attachments/files/16568702/RAJAPerf-speedup-Average.csv)

[RAJAPerf-fom.csv](https://github.com/user-attachments/files/16568704/RAJAPerf-fom.csv)

[RAJAPerf-kernels.csv](https://github.com/user-attachments/files/16568705/RAJAPerf-kernels.csv)
