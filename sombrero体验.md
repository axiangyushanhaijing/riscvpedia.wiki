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

