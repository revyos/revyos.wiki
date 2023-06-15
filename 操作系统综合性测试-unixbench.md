# unixbench 测试报告分析

## 摘要

对测试报告的每个项目进行说明。

## 操作步骤

```
$ sudo make -j4
$ sudo ./Run
```

得出如下结果：

```
   BYTE UNIX Benchmarks (Version 5.1.3)

   System: lpi4a: GNU/Linux
   OS: GNU/Linux -- 5.10.113-g7b352f5ac2ba -- #1 SMP PREEMPT Wed Apr 12 12:06:11 UTC 2023
   Machine: riscv64 (unknown)
   Language: en_US.utf8 (charmap="ANSI_X3.4-1968", collate="ANSI_X3.4-1968")
   18:23:12 up 25 min,  4 users,  load average: 0.23, 0.27, 0.21; runlevel Apr

------------------------------------------------------------------------
Benchmark Run: Sun Apr 23 2023 18:23:12 - 18:51:32
4 CPUs in system; running 1 parallel copy of tests

Dhrystone 2 using register variables       10240989.2 lps   (10.0 s, 7 samples)
Double-Precision Whetstone                     2647.5 MWIPS (10.0 s, 7 samples)
Execl Throughput                               1308.4 lps   (29.9 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks        137691.3 KBps  (30.0 s, 2 samples)
File Copy 256 bufsize 500 maxblocks           33995.0 KBps  (30.0 s, 2 samples)
File Copy 4096 bufsize 8000 maxblocks        473556.4 KBps  (30.0 s, 2 samples)
Pipe Throughput                              343090.9 lps   (10.0 s, 7 samples)
Pipe-based Context Switching                  39923.5 lps   (10.0 s, 7 samples)
Process Creation                               2004.5 lps   (30.0 s, 2 samples)
Shell Scripts (1 concurrent)                   2215.4 lpm   (60.0 s, 2 samples)
Shell Scripts (8 concurrent)                   1144.9 lpm   (60.1 s, 2 samples)
System Call Overhead                         485282.5 lps   (10.0 s, 7 samples)

System Benchmarks Index Values               BASELINE       RESULT    INDEX
Dhrystone 2 using register variables         116700.0   10240989.2    877.5
Double-Precision Whetstone                       55.0       2647.5    481.4
Execl Throughput                                 43.0       1308.4    304.3
File Copy 1024 bufsize 2000 maxblocks          3960.0     137691.3    347.7
File Copy 256 bufsize 500 maxblocks            1655.0      33995.0    205.4
File Copy 4096 bufsize 8000 maxblocks          5800.0     473556.4    816.5
Pipe Throughput                               12440.0     343090.9    275.8
Pipe-based Context Switching                   4000.0      39923.5     99.8
Process Creation                                126.0       2004.5    159.1
Shell Scripts (1 concurrent)                     42.4       2215.4    522.5
Shell Scripts (8 concurrent)                      6.0       1144.9   1908.2
System Call Overhead                          15000.0     485282.5    323.5
                                                                   ========
System Benchmarks Index Score                                         384.9

------------------------------------------------------------------------
Benchmark Run: Sun Apr 23 2023 18:51:32 - 19:19:56
4 CPUs in system; running 4 parallel copies of tests

Dhrystone 2 using register variables       40579308.1 lps   (10.0 s, 7 samples)
Double-Precision Whetstone                    10487.0 MWIPS (10.1 s, 7 samples)
Execl Throughput                               4034.5 lps   (29.9 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks        583723.1 KBps  (30.0 s, 2 samples)
File Copy 256 bufsize 500 maxblocks          169869.1 KBps  (30.0 s, 2 samples)
File Copy 4096 bufsize 8000 maxblocks       1553758.3 KBps  (30.0 s, 2 samples)
Pipe Throughput                             1366381.5 lps   (10.0 s, 7 samples)
Pipe-based Context Switching                 214505.5 lps   (10.0 s, 7 samples)
Process Creation                               9051.1 lps   (30.0 s, 2 samples)
Shell Scripts (1 concurrent)                   9002.0 lpm   (60.0 s, 2 samples)
Shell Scripts (8 concurrent)                   1243.8 lpm   (60.1 s, 2 samples)
System Call Overhead                        1919680.4 lps   (10.0 s, 7 samples)

System Benchmarks Index Values               BASELINE       RESULT    INDEX
Dhrystone 2 using register variables         116700.0   40579308.1   3477.2
Double-Precision Whetstone                       55.0      10487.0   1906.7
Execl Throughput                                 43.0       4034.5    938.2
File Copy 1024 bufsize 2000 maxblocks          3960.0     583723.1   1474.0
File Copy 256 bufsize 500 maxblocks            1655.0     169869.1   1026.4
File Copy 4096 bufsize 8000 maxblocks          5800.0    1553758.3   2678.9
Pipe Throughput                               12440.0    1366381.5   1098.4
Pipe-based Context Switching                   4000.0     214505.5    536.3
Process Creation                                126.0       9051.1    718.3
Shell Scripts (1 concurrent)                     42.4       9002.0   2123.1
Shell Scripts (8 concurrent)                      6.0       1243.8   2073.0
System Call Overhead                          15000.0    1919680.4   1279.8
                                                                   ========
System Benchmarks Index Score                                        1406.8
```

## 测试项说明

**表格说明**

| **测试项目** | **项目说明** | **基准线** |
| --- | --- | --- |
| Dhrystone 2 using register variables | 测试 string handling | 116700.0lps |
| Double-Precision Whetstone | 测试浮点数操作的速度和效率 | 55.0MWIPS |
| Execl Throughput | 此测试考察每秒钟可以执行的 execl 系统调用的次数 | 43.0lps |
| File Copy 1024 bufsize 2000 maxblocks | 测试从一个文件向另外一个文件传输数据的速率 | 3960.0KBps |
| File Copy 256 bufsize 500 maxblocks | 测试从一个文件向另外一个文件传输数据的速率 | 1655.0KBps |
| File Read 4096 bufsize 8000 maxblocks | 测试从一个文件向另外一个文件传输数据的速率 | 5800.0KBps |
| Pipe-based Context Switching | 测试两个进程（每秒钟）通过一个管道交换一个不断增长的整数的次数 | 12440.0lps |
| Pipe Throughput | 一秒钟内一个进程可以向一个管道写 512 字节数据然后再读回的次数 | 4000.0lps |
| Process Creation | 测试每秒钟一个进程可以创建子进程然后收回子进程的次数（子进程一定立即退出） | 126.0lps |
| Shell Scripts (8 concurrent) | 测试一秒钟内一个进程可以并发地开始一个shell 脚本的 n 个拷贝的次数，n 一般取值1，2，4，8 | 42.4lpm |
| System Call Overhead | 测试进入和离开操作系统内核的代价，即一次系统调用的代价 | 6.0lpm |


**文字说明**

- Dhrystone测试

---

测试聚焦在字符串处理，没有浮点运算操作。这个测试用于测试链接器编译、代码优化、内存缓存、等待状态、整数数据类型等，硬件和软件设计都会非常大的影响测试结果。

- Whetstone 测试

这项测试项目用于测试浮点运算效率和速度。这项测试项目包含若干个科学计算的典型性能模块，包含大量的C语言函数,sin cos sqrt exp和日志以及使用整数和浮点的数学操作。包含数组访问、条件分支和过程调用。

Execl Throughput（execl 吞吐，这里的execl是类unix系统非常重要的函数，非办公软件的execl）测试

这项测试测试每秒execl函数调用次数。execl是 exec函数家族的一部分，使用新的图形处理代替当前的图形处理。有许多命令和前端的execve()函数命令非常相似。

- File Copy测试

这项测试衡量文件数据从一个文件被传输到另外一个，使用大量的缓存。包括文件的读、写、复制测试，测试指标是一定时间内（默认是10秒）被重写、读、复制的字符数量。

- Pipe Throughput（管道吞吐）测试

pipe是简单的进程之间的通讯。管道吞吐测试是测试在一秒钟一个进程写512比特到一个管道中并且读回来的次数。管道吞吐测试和实际编程有差距。

- Pipe-based Context Switching （基于管道的上下文交互）测试

这项测试衡量两个进程通过管道交换和整数倍的增加吞吐的次数。基于管道的上下文切换和真实程序很类似。测试程序产生一个双向管道通讯的子线程。

- Process Creation(进程创建)测试

这项测试衡量一个进程能产生子线程并且立即退出的次数。新进程真的创建进程阻塞和内存占用，所以测试程序直接使用内存带宽。这项测试用于典型的比较大量的操作系统进程创建操作。

- Shell Scripts测试

shell脚本测试用于衡量在一分钟内，一个进程可以启动并停止shell脚本的次数，通常会测试1，2， 3， 4， 8 个shell脚本的共同拷贝，shell脚本是一套转化数据文件的脚本。

- System Call Overhead （系统调用消耗）测试

这项测试衡量进入和离开系统内核的消耗，例如，系统调用的消耗。程序简单重复的执行getpid调用（返回调用的进程id）。消耗的指标是调用进入和离开内核的执行时间。

- Graphical Tests（图形）测试

由”ubgears”程序组成，测试非常粗的2D和3D图形性能，尤其是3D测试非常有限。测试结果和硬件，系统合适的驱动关系很大。

## 结果分析

- 单核
| 测试项目 | 基准线 | 结果 | 结论 |
| --- | --- | --- | --- |
| Dhrystone 2 using register variables | 116700.0lps | 10240989.2 lps | 超过标准线 |
| Double-Precision Whetstone | 55.0MWIPS | 2647.5 MWIPS | 超过标准线 |
| Execl Throughput | 43.0lps | 1308.4 lps | 超过标准线 |
| File Copy 1024 bufsize 2000 maxblocks | 3960.0KBps | 137691.3 KBps | 超过标准线 |
| File Copy 256 bufsize 500 maxblocks | 1655.0KBps | 33995.0 KBps KBps | 超过标准线 |
| File Read 4096 bufsize 8000 maxblocks | 5800.0KBps | 473556.4 KBps | 超过标准线 |
| Pipe Throughput | 4000.0lps | 343090.9 lps | 超过标准线 |
| Process Creation | 126.0lps | 2004.5 lps | 超过标准线 |
| Shell Scripts (8 concurrent) | 42.4lpm | 1144.9 lpm | 超过标准线 |
| System Call Overhead | 6.0lpm | 1243.8 lpm | 超过标准线 |
| Pipe-based Context Switching | 12440.0lps | 39923.5 lps | 超过标准线 |
| Shell Scripts (1 concurrent) | 42.4 | 2215.4 lpm | 超过标准线 |
| System Benchmarks Index Score |  | 384.9 |  |


- 多核
| 测试项目 | 基准线 | 结果 | 结论 |
| --- | --- | --- | --- |
| Dhrystone 2 using register variables | 116700.0lps | 40579308.1 lps | 超过标准线 |
| Double-Precision Whetstone | 55.0MWIPS | 10487.0 MWIPS | 超过标准线 |
| Execl Throughput | 43.0lps | 4034.5 lps | 超过标准线 |
| File Copy 1024 bufsize 2000 maxblocks | 3960.0KBps | 583723.1 KBps | 超过标准线 |
| File Copy 256 bufsize 500 maxblocks | 1655.0KBps | 169869.1 KBps | 超过标准线 |
| File Read 4096 bufsize 8000 maxblocks | 5800.0KBps | 1553758.3 KBps | 超过标准线 |
| Pipe Throughput | 4000.0lps | 1366381.5 lps | 超过标准线 |
| Process Creation | 126.0lps | 9051.1 lps | 超过标准线 |
| Shell Scripts (8 concurrent) | 42.4lpm | 9002.0 lpm | 超过标准线 |
| System Call Overhead | 6.0lpm | 1243.8 lpm | 超过标准线 |
| Pipe-based Context Switching | 12440.0lps | 214505.5 lps | 超过标准线 |
| Shell Scripts (1 concurrent) | 42.4 | 9002.0 | 超过标准线 |
| System Benchmarks Index Score |  | 1406.8 |  |


## 结论

总体成绩较好，测试过程中未出现任何问题。