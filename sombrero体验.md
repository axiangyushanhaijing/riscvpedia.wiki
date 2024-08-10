## 简介
sombrero是一个基于晶格场理论应用（lattice field theory applications）的高性能计算基准实用程序。需要用到MPI库和MPI编译器。

## 安装mpich
```
sudo apt install mpich
```

## 下载
```
git clone https://github.com/sa2c/sombrero.git
```

## 构建
```
cd sombrero
vim Make/MkFlags
```
去掉Make/MkFlags中最后两行的注释，指定MPICC


```
# -*- makefile -*-

override CFLAGS += -std=c99

#Compiler
# Set these variables either here or in the environment. See
# https://www.gnu.org/software/make/manual/html_node/Implicit-Variables.html
# If you are using Spack, leave these commented out
# (Spack will manage them when building)
 MPICC = mpicc
 LDFLAGS =
```
## make
```
make
```
## 执行
```
./sombrero.sh -n 4 -s small
```

## 结果
```
[GEOMETRY][10] Global size is 32x24x24x24
[GEOMETRY][10] Proc grid is 2x2x1x1
[MAIN][0]SOMBRERO built from HiRep commit 6c436a2
[MAIN][0]Base SOMBRERO commit 093dec4
[MAIN][0]SOMBRERO built using shoplifter commit 7aaec76
[GEOMETRY][0]CId = 0 (0,0,0,0)
[GEOMETRY_INIT][0]Global size is 32x24x24x24
[GEOMETRY_INIT][0]Local size is 16x12x24x24
[GEOMETRY_INIT][0]Extended local size is 18x14x24x24
[GEOMETRY_INIT][0]The lattice borders are (1,1,0,0)
[GEOMETRY][0]Geometry variable checked
[GEOMETRY][0]Gauge field: size 145728 nbuffer 16
[GEOMETRY][0]Spinor field (EO): size 143424 nbuffer 8
[GEOMETRY][0]Even Spinor field: size 71712 nbuffer 4
[GEOMETRY][0]Odd Spinor field: size 71712 nbuffer 4
[CLOVER][10]Initial Coefficient: csw = 1.000000
[BCS][0]Gauge field: PERIODIC x PERIODIC PERIODIC PERIODIC
[BCS][0]Fermion fields: PERIODIC x PERIODIC PERIODIC PERIODIC
[MAIN][0] Performed 50 conjugate gradient iterations
[MAIN][0] Case 1: 43.95e9 floating point operations and 842.27e6 bytes communicated (both directions included)
[MAIN][0] Case 1: 52.18 flop per byte communicated
[MAIN][0] Case 1: 0.71 average arithmetic intensity estimate (DRAM or L3)
[RESULT][0] Case 1 43.95 Gflops in 56.517918 seconds
[RESULT][0] Case 1 0.78 Gflops/seconds
[MAIN][0]SOMBRERO built from HiRep commit 6c436a2
[MAIN][0]Base SOMBRERO commit 093dec4
[MAIN][0]SOMBRERO built using shoplifter commit 7aaec76
[GEOMETRY][0]CId = 0 (0,0,0,0)
[GEOMETRY_INIT][0]Global size is 32x24x24x24
[GEOMETRY_INIT][0]Local size is 16x12x24x24
[GEOMETRY_INIT][0]Extended local size is 18x14x24x24
[GEOMETRY_INIT][0]The lattice borders are (1,1,0,0)
[GEOMETRY][0]Geometry variable checked
[GEOMETRY][0]Gauge field: size 145728 nbuffer 16
[GEOMETRY][0]Spinor field (EO): size 143424 nbuffer 8
[GEOMETRY][0]Even Spinor field: size 71712 nbuffer 4
[GEOMETRY][0]Odd Spinor field: size 71712 nbuffer 4
[BCS][0]Gauge field: PERIODIC x PERIODIC PERIODIC PERIODIC
[BCS][0]Fermion fields: PERIODIC x PERIODIC PERIODIC PERIODIC
[MAIN][0] Performed 50 conjugate gradient iterations
[MAIN][0] Case 2: 93.25e9 floating point operations and 1263.40e6 bytes communicated (both directions included)
[MAIN][0] Case 2: 73.81 flop per byte communicated
[MAIN][0] Case 2: 0.88 average arithmetic intensity estimate (DRAM or L3)
[RESULT][0] Case 2 93.25 Gflops in 80.417114 seconds
[RESULT][0] Case 2 1.16 Gflops/seconds
[MAIN][0]SOMBRERO built from HiRep commit 6c436a2
[MAIN][0]Base SOMBRERO commit 093dec4
[MAIN][0]SOMBRERO built using shoplifter commit 7aaec76
[GEOMETRY][0]CId = 0 (0,0,0,0)
[GEOMETRY_INIT][0]Global size is 32x24x24x24
[GEOMETRY_INIT][0]Local size is 16x12x24x24
[GEOMETRY_INIT][0]Extended local size is 18x14x24x24
[GEOMETRY_INIT][0]The lattice borders are (1,1,0,0)
[GEOMETRY][0]Geometry variable checked
[GEOMETRY][0]Gauge field: size 145728 nbuffer 16
[GEOMETRY][0]Spinor field (EO): size 143424 nbuffer 8
[GEOMETRY][0]Even Spinor field: size 71712 nbuffer 4
[GEOMETRY][0]Odd Spinor field: size 71712 nbuffer 4
[BCS][0]Gauge field: PERIODIC x PERIODIC PERIODIC PERIODIC
[BCS][0]Fermion fields: PERIODIC x PERIODIC PERIODIC PERIODIC
[MAIN][0] Performed 50 conjugate gradient iterations
[MAIN][0] Case 3: 93.25e9 floating point operations and 1263.40e6 bytes communicated (both directions included)
[MAIN][0] Case 3: 73.81 flop per byte communicated
[MAIN][0] Case 3: 0.88 average arithmetic intensity estimate (DRAM or L3)
[RESULT][0] Case 3 93.25 Gflops in 100.587700 seconds
[RESULT][0] Case 3 0.93 Gflops/seconds
[MAIN][0]SOMBRERO built from HiRep commit 6c436a2
[MAIN][0]Base SOMBRERO commit 093dec4
[MAIN][0]SOMBRERO built using shoplifter commit 7aaec76
[GEOMETRY][0]CId = 0 (0,0,0,0)
[GEOMETRY_INIT][0]Global size is 32x24x24x24
[GEOMETRY_INIT][0]Local size is 16x12x24x24
[GEOMETRY_INIT][0]Extended local size is 18x14x24x24
[GEOMETRY_INIT][0]The lattice borders are (1,1,0,0)
[GEOMETRY][0]Geometry variable checked
[GEOMETRY][0]Gauge field: size 145728 nbuffer 16
[GEOMETRY][0]Spinor field (EO): size 143424 nbuffer 8
[GEOMETRY][0]Even Spinor field: size 71712 nbuffer 4
[GEOMETRY][0]Odd Spinor field: size 71712 nbuffer 4
[BCS][0]Gauge field: PERIODIC x PERIODIC PERIODIC PERIODIC
[BCS][0]Fermion fields: PERIODIC x PERIODIC PERIODIC PERIODIC
[MAIN][0] Performed 50 conjugate gradient iterations
[MAIN][0] Case 4: 160.77e9 floating point operations and 1684.54e6 bytes communicated (both directions included)
[MAIN][0] Case 4: 95.44 flop per byte communicated
[MAIN][0] Case 4: 1.01 average arithmetic intensity estimate (DRAM or L3)
[RESULT][0] Case 4 160.77 Gflops in 165.449661 seconds
[RESULT][0] Case 4 0.97 Gflops/seconds
[MAIN][0]SOMBRERO built from HiRep commit 6c436a2
[MAIN][0]Base SOMBRERO commit 093dec4
[MAIN][0]SOMBRERO built using shoplifter commit 7aaec76
[GEOMETRY][0]CId = 0 (0,0,0,0)
[GEOMETRY_INIT][0]Global size is 32x24x24x24
[GEOMETRY_INIT][0]Local size is 16x12x24x24
[GEOMETRY_INIT][0]Extended local size is 18x14x24x24
[GEOMETRY_INIT][0]The lattice borders are (1,1,0,0)
[GEOMETRY][0]Geometry variable checked
[GEOMETRY][0]Gauge field: size 145728 nbuffer 16
[GEOMETRY][0]Spinor field (EO): size 143424 nbuffer 8
[GEOMETRY][0]Even Spinor field: size 71712 nbuffer 4
[GEOMETRY][0]Odd Spinor field: size 71712 nbuffer 4
[BCS][0]Gauge field: PERIODIC x PERIODIC PERIODIC PERIODIC
[BCS][0]Fermion fields: PERIODIC x PERIODIC PERIODIC PERIODIC
[MAIN][0] Performed 50 conjugate gradient iterations
[MAIN][0] Case 5: 350.46e9 floating point operations and 2526.81e6 bytes communicated (both directions included)
[MAIN][0] Case 5: 138.70 flop per byte communicated
[MAIN][0] Case 5: 1.20 average arithmetic intensity estimate (DRAM or L3)
[RESULT][0] Case 5 350.46 Gflops in 358.223206 seconds
[RESULT][0] Case 5 0.98 Gflops/seconds
[MAIN][0]SOMBRERO built from HiRep commit 6c436a2
[MAIN][0]Base SOMBRERO commit 093dec4
[MAIN][0]SOMBRERO built using shoplifter commit 7aaec76
[GEOMETRY][0]CId = 0 (0,0,0,0)
[GEOMETRY_INIT][0]Global size is 32x24x24x24
[GEOMETRY_INIT][0]Local size is 16x12x24x24
[GEOMETRY_INIT][0]Extended local size is 18x14x24x24
[GEOMETRY_INIT][0]The lattice borders are (1,1,0,0)
[GEOMETRY][0]Geometry variable checked
[GEOMETRY][0]Gauge field: size 145728 nbuffer 16
[GEOMETRY][0]Spinor field (EO): size 143424 nbuffer 8
[GEOMETRY][0]Even Spinor field: size 71712 nbuffer 4
[GEOMETRY][0]Odd Spinor field: size 71712 nbuffer 4
[BCS][0]Gauge field: PERIODIC x PERIODIC PERIODIC PERIODIC
[BCS][0]Fermion fields: PERIODIC x PERIODIC PERIODIC PERIODIC
[MAIN][0] Performed 50 conjugate gradient iterations
[MAIN][0] Case 6: 948.47e9 floating point operations and 4211.34e6 bytes communicated (both directions included)
[MAIN][0] Case 6: 225.22 flop per byte communicated
[MAIN][0] Case 6: 1.43 average arithmetic intensity estimate (DRAM or L3)
[RESULT][0] Case 6 948.47 Gflops in 976.816223 seconds
[RESULT][0] Case 6 0.97 Gflops/seconds
[RESULT] SUM 1690.15 Gflops in 1738.01 seconds
[RESULT] SUM 0.97 Gflops/seconds
```
 SUM =0.97 Gflops/seconds

