# Tools
记录各种用到的工具
- [HPC/ML/OS/SW性能工具总结](https://zhuanlan.zhihu.com/p/673459718)

## 热点分析
热点分析通常通过使用 性能分析工具 来实现，工具会提供每个函数、方法、代码块的执行时间、调用次数、CPU 占用率等信息，帮助开发人员识别耗时最多的部分。

### 常见的热点分析方法
- 调用图（Call Graph）：通过调用图分析函数之间的调用关系，找到调用最频繁的部分。
- 性能剖析（Profiling）：通过工具生成程序运行时的性能数据，分析哪些函数或代码块占用了最多的时间或资源。
- 热代码路径（Hot Code Path）分析：关注那些频繁执行的路径或分支，优化这些路径的性能。
- 内存热点分析：分析程序中哪些数据结构或对象频繁创建、销毁，导致内存管理不善或频繁的垃圾回收。

### 实际操作
- 函数级分析：分析程序中的每个函数，找出耗时最多的函数并进行优化。
- 多线程/并发分析：对于并发程序，热点分析还要考虑线程的执行时间、锁竞争和同步问题，识别线程间的性能瓶颈。
- 内存分析：分析内存的分配和释放，找出内存泄漏或频繁的内存分配导致的性能瓶颈。

## 性能分析工具
### gprof：GNU profile工具
- 适用语言：C、C++、Pascal、Fortran
- 介绍：用于程序的性能优化以及程序瓶颈问题的查找和解决。通过分析应用程序运行时产生的“flat profile”，可以得到每个函数的调用次数，每个函数消耗的处理器时间，也可以得到函数的“调用关系图”，包括函数调用的层次关系，每个函数调用花费了多少时间。
- 缺点：对并行程序支持较差。

**使用步骤：**
- 1、用gcc、g++、xlC编译程序时，使用-pg参数，如：g++ -pg -o test test.cpp。编译器会自动在目标代码中插入用于性能测试的代码片断，这些代码在程序运行时采集并记录函数的调用关系和调用次数，并记录函数自身执行时间和被调用函数的执行时间。
- 2、执行编译后的可执行程序，如：./test。该步骤运行程序的时间会稍慢于正常编译的可执行程序的运行时间。程序运行结束后，会在程序所在路径下生成一个缺省文件名为gmon.out的文件，这个文件就是记录程序运行的性能、调用关系、调用次数等信息的数据文件。
- 3、使用gprof命令来分析记录程序运行信息的gmon.out文件，如：gprof test gmon.out。则可以在显示器上看到函数调用相关的统计、分析信息。

### Perf
- 适用语言： C, C++
- 平台： Linux
- 特点： Perf 是 Linux内置的性能分析工具，可用于分析 CPU 使用率、内存访问、系统调用等。它是一个命令行工具。事实上，并不是所有的Linux都有Perf工具，有部分超算没有安装Perf。

Perf是一个**很大的工具**，此处仅展示分析某个应用的的用法。
**使用步骤（使用gprof的那个可执行文件）**：
- 1、perf record ./test，部分性能参数需要root权限
- 2、perf report

**References**
- https://www.brendangregg.com/perf.html
- [perf tutorial](https://perfwiki.github.io/main/)
- [WSL2安装perf](https://blog.csdn.net/qq_17743307/article/details/123081487)
- [perf原理及火焰图](https://zhuanlan.zhihu.com/p/530622057)
- [perf分析c热点函数](https://zhuanlan.zhihu.com/p/134721612)

**perf简单例子-程序调用栈火焰图**
```
perf record -F 99 -p 2347 -g -- sleep 30
# perf record表示采集系统事件, 没有使用 -e 指定采集事件, 则默认采集 cycles(即 CPU clock 周期), -F 99 表示每秒 99 次, -p 2347 是进程号, 即对哪个进程进行分析, -g 表示记录调用栈, sleep 30 则是持续 30 秒.
# 统计每个调用栈出现的百分比, 然后从高到低排列
perf report -n –stdio
# 解析perf收集的信息
perf script -i perf.data &> perf.unfold
# 生成折叠后的调用栈
# 使用开源软件：https://github.com/brendangregg/FlameGraph.git
./stackcollapse-perf.pl perf.unfold &> perf.folded
# 生成火焰图
./flamegraph.pl perf.folded > perf.svg
```
**perf简单例子-分析热点函数、指令**
```
# 通过-g选项保留源代码信息
gcc -g test.c -o test
# 通过perf record命令对test程序采样，-g表示采样调用栈
perf record -F 999 ./test
# 查看热点分布
perf report
# 查看热点函数testA中的热点指令及语句
perf annotate --stdio --symbol=testA
```

### Nsight computing
- 适用语言：CUDA
-平台：windows，Linux

**使用方案：**
- 1、在windows上配置Nsight Computing
- 2、指定需要执行的cuda程序，可以远程指定
- 3、等待运行完成，查看分析结果

问题：
- 不稳定，并不是所有程序都可以进行性能分析。

### Intel VTune Profiler
- 适用语言： 多语言支持
- 平台： Windows、Linux
- 特点： Intel VTune Profiler 是一个功能强大的性能分析工具，可用于分析 CPU 使用率、内存访问、多线程性能等。适用于 **Intel** 处理器。
- 可以看到 perf 看不到L3cache 等硬件特性

**references**
- https://www.cnblogs.com/bandaoyu/p/16751995.html
- https://zhuanlan.zhihu.com/p/12642264312
- https://blog.csdn.net/yaojingqingcheng/article/details/120335335

### TAU
- 适用语言： C、C++、python
- 官网：https://www.cs.uoregon.edu/research/tau/home.php
- 特点： 是一个面向MPI与OpenMP并行程序的profiler，在目前看到的OpenMPI的Profiler中算是比较健全的一个。相比于Intel的vtune面向OpenMPI的时候会有些限制，TAU可以根据不同的MPI发行版重新编译。

**references**
- [TAU Profiler安装](https://www.cnblogs.com/undermyth/p/17253435.html)
- [python](https://www.cs.uoregon.edu/research/tau/docs/newguide/ch03s09.html)
- [使用性能测试工具TAU测试MPI程序记录](https://blog.csdn.net/Johnsonjjj/article/details/103731954)
- [深入解析TAU工具](https://www.showapi.com/news/article/66c15dc24ddd79f11a0f7cee)

### HPCtoolkit
- 适用语言： C、C++、CUDA
- 官网：[HPCToolkit](https://github.com/HPCToolkit)
- 特点：支持CUDA