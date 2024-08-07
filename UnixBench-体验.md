### 前言
UnixBench是一个广泛使用的基准测试工具，用于评估类Unix系统（包括Unix、BSD和Linux）的性能。它通过一系列测试来衡量系统的不同方面，包括CPU、内存、文件I/O、网络等，并生成与基线系统相比较的指数值，从而提供一个易于理解的性能指标。

UnixBench的安装和使用相对简单，用户可以从官方网站或GitHub下载源代码，然后通过make命令进行编译，最后执行./Run来运行测试。测试完成后，结果会显示在终端上，并在results目录下生成详细的测试报告。

### 查看CPU信息
`cat /proc/cpuinfo`

```
debian@revyos-meles:~/byte-unixbench/UnixBench$ cat /proc/cpuinfo
processor       : 0
hart            : 0
isa             : rv64imafdcvsu
mmu             : sv39
cpu-freq        : 1.848Ghz
cpu-icache      : 64KB
cpu-dcache      : 64KB
cpu-l2cache     : 1MB
cpu-tlb         : 1024 4-ways
cpu-cacheline   : 64Bytes
cpu-vector      : 0.7.1

processor       : 1
hart            : 1
isa             : rv64imafdcvsu
mmu             : sv39
cpu-freq        : 1.848Ghz
cpu-icache      : 64KB
cpu-dcache      : 64KB
cpu-l2cache     : 1MB
cpu-tlb         : 1024 4-ways
cpu-cacheline   : 64Bytes
cpu-vector      : 0.7.1

processor       : 2
hart            : 2
isa             : rv64imafdcvsu
mmu             : sv39
cpu-freq        : 1.848Ghz
cpu-icache      : 64KB
cpu-dcache      : 64KB
cpu-l2cache     : 1MB
cpu-tlb         : 1024 4-ways
cpu-cacheline   : 64Bytes
cpu-vector      : 0.7.1

processor       : 3
hart            : 3
isa             : rv64imafdcvsu
mmu             : sv39
cpu-freq        : 1.848Ghz
cpu-icache      : 64KB
cpu-dcache      : 64KB
cpu-l2cache     : 1MB
cpu-tlb         : 1024 4-ways
cpu-cacheline   : 64Bytes
cpu-vector      : 0.7.1
```

### 下载Unixbench
```
git clone https://github.com/kdlucas/byte-unixbench.git
cd byte-unixbench/UnixBench
```
查看unixbench的github的提交记录，发现： https://github.com/kdlucas/byte-unixbench/commit/a07fcc03264915c624f0e4818993c5b4df3fa703

![image](https://github.com/user-attachments/assets/9a00f06b-5f7c-4947-b943-629a38ed6f41)

此时unixbench已经支持riscv64，故如果参考网络上其他教程，需要注意，不用再针对性的修改Makefile

### 构建
`make`

![unixbench-make](https://github.com/user-attachments/assets/16a4fa94-0e2e-4175-8294-80ba6edf521e)


### 
`./Run`

![run](https://github.com/user-attachments/assets/bb98c535-7607-4b78-9afb-02275dfbbb97)


```
debian@revyos-meles:~/byte-unixbench/UnixBench$ ./Run
make all
make[1]: Entering directory '/home/debian/byte-unixbench/UnixBench'
make distr
make[2]: Entering directory '/home/debian/byte-unixbench/UnixBench'
Checking distribution of files
./pgms  exists
./src  exists
./testdir  exists
./tmp  exists
./results  exists
make[2]: Leaving directory '/home/debian/byte-unixbench/UnixBench'
make programs
make[2]: Entering directory '/home/debian/byte-unixbench/UnixBench'
make[2]: Nothing to be done for 'programs'.
make[2]: Leaving directory '/home/debian/byte-unixbench/UnixBench'
make[1]: Leaving directory '/home/debian/byte-unixbench/UnixBench'
sh: 1: 3dinfo: not found

   #    #  #    #  #  #    #          #####   ######  #    #   ####   #    #
   #    #  ##   #  #   #  #           #    #  #       ##   #  #    #  #    #
   #    #  # #  #  #    ##            #####   #####   # #  #  #       ######
   #    #  #  # #  #    ##            #    #  #       #  # #  #       #    #
   #    #  #   ##  #   #  #           #    #  #       #   ##  #    #  #    #
    ####   #    #  #  #    #          #####   ######  #    #   ####   #    #

   Version 5.1.3                      Based on the Byte Magazine Unix Benchmark

   Multi-CPU version                  Version 5 revisions by Ian Smith,
                                      Sunnyvale, CA, USA
   January 13, 2011                   johantheghost at yahoo period com

------------------------------------------------------------------------------
   Use directories for:
      * File I/O tests (named fs***) = /home/debian/byte-unixbench/UnixBench/tmp
      * Results                      = /home/debian/byte-unixbench/UnixBench/results
------------------------------------------------------------------------------


1 x Dhrystone 2 using register variables  1 2 3 4 5 6 7 8 9 10

1 x Double-Precision Whetstone  1 2 3 4 5 6 7 8 9 10

1 x Execl Throughput  1 2 3

1 x File Copy 1024 bufsize 2000 maxblocks  1 2 3

1 x File Copy 256 bufsize 500 maxblocks  1 2 3

1 x File Copy 4096 bufsize 8000 maxblocks  1 2 3

1 x Pipe Throughput  1 2 3 4 5 6 7 8 9 10

1 x Pipe-based Context Switching  1 2 3 4 5 6 7 8 9 10

1 x Process Creation  1 2 3

1 x System Call Overhead  1 2 3 4 5 6 7 8 9 10

1 x Shell Scripts (1 concurrent)  1 2 3

1 x Shell Scripts (8 concurrent)  1 2 3

4 x Dhrystone 2 using register variables  1 2 3 4 5 6 7 8 9 10

4 x Double-Precision Whetstone  1 2 3 4 5 6 7 8 9 10

4 x Execl Throughput  1 2 3

4 x File Copy 1024 bufsize 2000 maxblocks  1 2 3

4 x File Copy 256 bufsize 500 maxblocks  1 2 3

4 x File Copy 4096 bufsize 8000 maxblocks  1 2 3

4 x Pipe Throughput  1 2 3 4 5 6 7 8 9 10

4 x Pipe-based Context Switching  1 2 3 4 5 6 7 8 9 10

4 x Process Creation  1 2 3

4 x System Call Overhead  1 2 3 4 5 6 7 8 9 10

4 x Shell Scripts (1 concurrent)  1 2 3

4 x Shell Scripts (8 concurrent)  1 2 3

========================================================================
   BYTE UNIX Benchmarks (Version 5.1.3)

   System: revyos-meles: GNU/Linux
   OS: GNU/Linux -- 5.10.113-th1520 -- #2024.07.20.13.28+d8f77de53 SMP PREEMPT Sat Jul 20 13:29:42 UTC
   Machine: riscv64 (unknown)
   Language: en_US.utf8 (charmap="UTF-8", collate="UTF-8")
   12:09:26 up 42 min,  2 users,  load average: 0.20, 0.13, 0.08; runlevel 2024-08-07

------------------------------------------------------------------------
Benchmark Run: Wed Aug 07 2024 12:09:26 - 12:37:46
4 CPUs in system; running 1 parallel copy of tests

Dhrystone 2 using register variables       14118086.6 lps   (10.0 s, 7 samples)
Double-Precision Whetstone                     2647.5 MWIPS (10.0 s, 7 samples)
Execl Throughput                                858.6 lps   (29.9 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks        110438.7 KBps  (30.0 s, 2 samples)
File Copy 256 bufsize 500 maxblocks           29978.5 KBps  (30.0 s, 2 samples)
File Copy 4096 bufsize 8000 maxblocks        366677.6 KBps  (30.0 s, 2 samples)
Pipe Throughput                              286044.3 lps   (10.0 s, 7 samples)
Pipe-based Context Switching                  14961.8 lps   (10.0 s, 7 samples)
Process Creation                                893.6 lps   (30.0 s, 2 samples)
Shell Scripts (1 concurrent)                   1953.8 lpm   (60.0 s, 2 samples)
Shell Scripts (8 concurrent)                    888.2 lpm   (60.0 s, 2 samples)
System Call Overhead                         322314.4 lps   (10.0 s, 7 samples)

System Benchmarks Index Values               BASELINE       RESULT    INDEX
Dhrystone 2 using register variables         116700.0   14118086.6   1209.8
Double-Precision Whetstone                       55.0       2647.5    481.4
Execl Throughput                                 43.0        858.6    199.7
File Copy 1024 bufsize 2000 maxblocks          3960.0     110438.7    278.9
File Copy 256 bufsize 500 maxblocks            1655.0      29978.5    181.1
File Copy 4096 bufsize 8000 maxblocks          5800.0     366677.6    632.2
Pipe Throughput                               12440.0     286044.3    229.9
Pipe-based Context Switching                   4000.0      14961.8     37.4
Process Creation                                126.0        893.6     70.9
Shell Scripts (1 concurrent)                     42.4       1953.8    460.8
Shell Scripts (8 concurrent)                      6.0        888.2   1480.3
System Call Overhead                          15000.0     322314.4    214.9
                                                                   ========
System Benchmarks Index Score                                         288.5

------------------------------------------------------------------------
Benchmark Run: Wed Aug 07 2024 12:37:46 - 13:06:07
4 CPUs in system; running 4 parallel copies of tests

Dhrystone 2 using register variables       56394389.7 lps   (10.0 s, 7 samples)
Double-Precision Whetstone                    10568.9 MWIPS (10.0 s, 7 samples)
Execl Throughput                               2921.6 lps   (29.9 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks        478738.5 KBps  (30.0 s, 2 samples)
File Copy 256 bufsize 500 maxblocks          129960.4 KBps  (30.0 s, 2 samples)
File Copy 4096 bufsize 8000 maxblocks       1327513.9 KBps  (30.0 s, 2 samples)
Pipe Throughput                             1125004.1 lps   (10.0 s, 7 samples)
Pipe-based Context Switching                 185377.2 lps   (10.0 s, 7 samples)
Process Creation                               5056.7 lps   (30.0 s, 2 samples)
Shell Scripts (1 concurrent)                   7003.9 lpm   (60.0 s, 2 samples)
Shell Scripts (8 concurrent)                    962.2 lpm   (60.1 s, 2 samples)
System Call Overhead                        1289305.8 lps   (10.0 s, 7 samples)

System Benchmarks Index Values               BASELINE       RESULT    INDEX
Dhrystone 2 using register variables         116700.0   56394389.7   4832.4
Double-Precision Whetstone                       55.0      10568.9   1921.6
Execl Throughput                                 43.0       2921.6    679.4
File Copy 1024 bufsize 2000 maxblocks          3960.0     478738.5   1208.9
File Copy 256 bufsize 500 maxblocks            1655.0     129960.4    785.3
File Copy 4096 bufsize 8000 maxblocks          5800.0    1327513.9   2288.8
Pipe Throughput                               12440.0    1125004.1    904.3
Pipe-based Context Switching                   4000.0     185377.2    463.4
Process Creation                                126.0       5056.7    401.3
Shell Scripts (1 concurrent)                     42.4       7003.9   1651.9
Shell Scripts (8 concurrent)                      6.0        962.2   1603.7
System Call Overhead                          15000.0    1289305.8    859.5
                                                                   ========
System Benchmarks Index Score                                        1148.2
```
