## 前言

## 下载构建CoreMark

### 获取源码
EEMBC将CoreMark源码托管在GitHub上，可以访问以下链接获得源码；也可以通过git命令下载到本地。

https://github.com/eembc/coremark
参考连接进行编译构建

```
git clone https://github.com/eembc/coremark.git
make
```

![image](https://github.com/user-attachments/assets/06cf7c11-ceb5-463a-87ce-597554418f6d)

### 编译

* 单核编译

` make compile  XCFLAGS="-DMULTITHREAD=1 -DUSE_PTHREAD"`

![image](https://github.com/user-attachments/assets/2f3ec016-acb2-4835-a81c-26edf64fb6fa)


* 多核编译-4核

`make compile  XCFLAGS="-DMULTITHREAD=4 -DUSE_PTHREAD"`

![image](https://github.com/user-attachments/assets/4619f316-1e18-4fe8-9f66-6810ea4bad3f)

## 结果

* 单核结果
```
debian@revyos-meles:~/coremark$ ./coremark.exe
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 13162
Total time (secs): 13.162000

## 结果

* 单核结果
```
debian@revyos-meles:~/coremark$ ./coremark.exe
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 13162
Total time (secs): 13.162000
Iterations/Sec   : 8357.392494
Iterations       : 110000
Compiler version : GCC13.2.0

Iterations/Sec   : 8357.392494
Iterations       : 110000
Compiler version : GCC13.2.0
Compiler flags   : -O2 -DMULTITHREAD=1 -DUSE_PTHREAD  -lrt
Memory location  : Please put data memory location here
                        (e.g. code in flash, data on heap etc)
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[0]crcfinal      : 0x33ff
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 8357.392494 / GCC13.2.0 -O2 -DMULTITHREAD=1 -DUSE_PTHREAD  -lrt / Heap
```
得分：8357.392494

* 多核-4核
```
debian@revyos-meles:~/coremark$ ./coremark.exe
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 15307
Total time (secs): 15.307000
Iterations/Sec   : 28745.018619
Iterations       : 440000
Compiler version : GCC13.2.0
Compiler flags   : -O2 -DMULTITHREAD=4 -DUSE_PTHREAD  -lrt
Parallel PThreads : 4
Memory location  : Please put data memory location here
                        (e.g. code in flash, data on heap etc)
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[1]crclist       : 0xe714
[2]crclist       : 0xe714
[3]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[1]crcmatrix     : 0x1fd7
[2]crcmatrix     : 0x1fd7
[3]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[1]crcstate      : 0x8e3a
[2]crcstate      : 0x8e3a
[3]crcstate      : 0x8e3a
[0]crcfinal      : 0x33ff
[1]crcfinal      : 0x33ff
[2]crcfinal      : 0x33ff
[3]crcfinal      : 0x33ff
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 28745.018619 / GCC13.2.0 -O2 -DMULTITHREAD=4 -DUSE_PTHREAD  -lrt / Heap / 4:PThreads
```
得分：CoreMark 1.0 : 28745.018619