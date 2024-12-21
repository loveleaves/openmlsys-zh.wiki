# hpc-learning
> https://github.com/l0ngc/hpc-learning/blob/main/README.md

本库用来整理HPC及相关领域的学习资料，由于个人能力有限，且HPC相关内容浩如烟海，欢迎多多提Issue并且一起维护。

另外，推荐[CS自学指南](https://csdiy.wiki/)，这是一个北大老哥整理的很好的相关资源，我这里没有推荐到的，推荐去那边参考

## 两大定律
### 1. Amdahl's Law
阿姆达尔定律是一个计算机科学界的经验法则，因IBM公司计算机架构师吉恩·阿姆达尔而得名。吉恩·阿姆达尔在1967年发表的论文中提出了这个重要定律。
     阿姆达尔定律主要用于发现仅仅系统的部分得到改进，整体系统可以得到的最大期望改进。它经常用于并行计算领域，用来预测适用多个处理器时理论上的最大加速比。在我们的性能调优领域，我们利用此定律有助于我们解决或者缓解性能瓶颈问题。
     阿姆达尔定律的模型阐释了我们现实生产中串行资源争用时候的现象。如下图模型，一个系统中，不可避免有一些资源必须串行访问，这限制了我们的加速比，即使我们增加了并发数（横轴），但取得效果并不理想，难以获得线性扩展能力(图中直线)。
`加速比=没有改进前的算法耗时/改进后的算法耗时`

### 2. Gustafson's Law
     Gustafson定律(Gustafson’s law)阐述了数据并行带来的影响。Gustafson 定律是由 John L. Gustafson 在1988年提出的。是并行计算领域除了 Amdahl 定律之后又一个重要定律。Gustafson定律看待加速比的角度会有所不同，其站在对于大量数据流处理过程中，针对重复工作的分布式运算带来的加速特性，而不仅仅局限在一个单一的程序进程&单一的计算机上，串行的部分主要在于数据的分配预处理以及计算结果的收集汇总处理上。

## 内容包括
- 基础课程
  - C/C++
  - 计算机架构
  - 并行计算原理
  - GPGPU
  - 相关知识
- 进阶方向
  - 深度学习系统
  - 深度学习编译
  - 量化金融开发(Quant dev) 
- 项目
  - 线性代数
  - 深度学习
  - 并行计算
  - 深度学习编译
  - 高性能算子
  - 量化金融开发


课程及相关分枝包括以下内容
- 书籍 📚
- 课程 🖥️
- 相关资料🗂️

# 基础课程
## C/C++
- 📚
  - [C++ Primer](https://zhjwpku.com/assets/pdf/books/C++.Primer.5th.Edition_2013.pdf)
  - [Effective Modern C++](https://www.amazon.com/Effective-Modern-Specific-Ways-Improve/dp/1491903996/ref=sr_1_1?crid=2YG6ECDD8JW5M&keywords=effective+modern+c%2B%2B&qid=1555244788&s=books&sprefix=effective+modern+%2Cstripbooks-intl-ship%2C214&sr=1-1)
  - [现代 C++ 教程：高速上手 C++ 11/14/17/20](https://changkun.de/modern-cpp/)
- 🖥️
  - [南科大计算机系:快速学习C和C++](https://www.bilibili.com/video/BV1Vf4y1P7pq/)
  - [现代C++中的高性能并行编程与优化](https://www.bilibili.com/video/BV1fa411r7zp/)

- 🗂️
  - [Hacking C++ 现代c++学习路线、Cheatsheet以及新feature](https://hackingcpp.com/index.html)
  - [Cpp官方参考指南](https://en.cppreference.com/w/)

## 计算机架构
- 📚
  - [计算机系统架构](http://acs.pub.ro/~cpop/SMPA/Computer%20Architecture%20A%20Quantitative%20Approach%20(5th%20edition).pdf)
  - [深入理解计算机系统](https://github.com/Sorosliu1029/CSAPP-Labs/blob/master/Computer%20Systems%20A%20Programmers%20Perspective%20(3rd).pdf)
- 🖥️
  - [ETH:Computer Architecture](https://safari.ethz.ch/architecture/)

- 🗂️

## 并行计算
- 📚
  - [High Performance Parallel Runtimes](https://www.degruyter.com/document/doi/10.1515/9783110632729/html)
  - [C++ Concurrency In Action, C++并发编程实践](https://github.com/xiaoweiChen/CPP-Concurrency-In-Action-2ed-2019)

- 🖥️
  - [伯克利CS267：并行计算应用](https://sites.google.com/lbl.gov/cs267-spr2021)
  - [CMU 15-418/618:并行计算架构及编程](http://15418.courses.cs.cmu.edu/spring2016/home)
  - [MIT:软件系统性能优化](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/)
  - [MIT:软件系统性能优化, 中翻](https://b23.tv/5vXhKWL)
- 🗂️

## GPGPU
- 📚
  - [通用图形处理器架构](https://link.springer.com/book/10.1007/978-3-031-01759-9)
  - [CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model)

- 🖥️
  - [NVIDIA, CUDA Training Series](https://www.youtube.com/playlist?list=PL6RdenZrxrw-zNX7uuGppWETdxt_JxdMj)
- 🗂️
  - [如何开发机器学习系统：高性能GPU矩阵乘法](https://zhuanlan.zhihu.com/p/531498210)
  - [CUDA Training Series, Exercises](https://github.com/olcf/cuda-training-series?tab=readme-ov-file)

# 进阶方向
## 深度学习系统
- 📚
  - [机器学习系统：设计和实现](https://github.com/openmlsys/openmlsys-zh)

- 🖥️
  - [CMU10-414/714:深度学习系统](https://dlsyscourse.org/lectures/)

- 🗂️

## 深度学习编译
- 📚 

- 🖥️ 
  - [陈天奇:MLC-机器学习编译](https://space.bilibili.com/1663273796/channel/collectiondetail?sid=499979)

- 🗂️
  - [tvm_mlir_learn](https://github.com/BBuf/tvm_mlir_learn)

## 量化金融开发(Quant dev)
- 📚 

- 🖥️

- 🗂️

## 项目
- 线性代数
  - [OpenBLAS](https://www.openblas.net/)
  - [Eigen Core](https://eigen.tuxfamily.org/index.php?title=Main_Page)
  - [CUTLASS3.0](https://github.com/NVIDIA/cutlass)

- 深度学习框架
  - [TensorRT](https://github.com/NVIDIA/cutlass)
  - [tensorflow](https://github.com/tensorflow/tensorflow)
  - [PyTorch](https://github.com/pytorch/pytorch)
  - [MindSpore](https://github.com/mindspore-ai/mindspore)


- 并行计算
  - [OpenMP](https://github.com/llvm/llvm-project/tree/main/openmp)

- 深度学习编译
  - [MLIR](https://mlir.llvm.org/)
  - [TVM](https://github.com/apache/tvm)

  
- 高性能算子库
  - [OpenPPL](https://openppl.ai/home)

- Python加速库
  - [taichi](https://github.com/taichi-dev/taichi)
  - [numba](https://github.com/numba/numba)
  - [pybind11](https://github.com/pybind/pybind11)
  - [cython](https://github.com/cython/cython)

- 量化金融开发
  - [backtrader](https://github.com/mementum/backtrader)
  - [qlib](https://github.com/microsoft/qlib)
  - [zipline](https://github.com/quantopian/zipline)
  - [TA-Lib](https://github.com/TA-Lib/ta-lib-python)