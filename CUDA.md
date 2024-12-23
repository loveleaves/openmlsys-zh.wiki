# CUDA

## 介绍
CUDA（Compute Unified Device Architecture，统⼀计算架构）是由 NVIDIA 开发的并行计算平台和编程模型，旨在利用 NVIDIA GPU（图形处理单元）强大的并行计算能力来加速计算密集型任务。CUDA 提供了一种编程接口，让程序员能够直接访问 GPU 上的计算资源。通过并行化计算任务，可以显著提升执行效率。GPU 相较于 CPU，在处理大量并行任务时具有显著的优势，通常拥有成百上千的处理核心（CUDA 核心），能够同时执行大量的操作。
- 核心指标：核心数、GPU显存容量、GPU计算峰值、显存带宽
- GPU不能单独计算，CPU+GPU组成异构计算架构：CPU起到控制作用，一般称为主机（Host）；GPU可以看作CPU的协处理器，一般称为设备（Device）；主机和设备之间内存访问一般通过PCIe总线链接。
-  CUDA 提供两层API接口：CUDA驱动(driver)API和CUDA运行时(runtime)API

## References
- [《CUDA 并行程序设计-GPU 编程指南》](https://github.com/SeventhBlue/cudaLearningMaterials_2/blob/master/CUDA%E5%B9%B6%E8%A1%8C%E7%A8%8B%E5%BA%8F%E8%AE%BE%E8%AE%A1-GPU%E7%BC%96%E7%A8%8B%E6%8C%87%E5%8D%97-%E9%AB%98%E6%B8%85%E6%89%AB%E6%8F%8F-%E4%B8%AD%E8%8B%B1%E6%96%87/CUDA%20Programming%20A%20Developer's%20Guide%20to%20Parallel%20Computing%20with%20GPUs.pdf) 第5、6、9章
- https://github.com/loveleaves/ML_CPP/tree/main/ParallelFramework/CUDA
- [cuda docs](https://docs.nvidia.com/cuda/index.html)、[programming-guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html)、[best-practices-guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [CIS 5650-GPU Programming and Architecture](https://cis5650-fall-2024.github.io/)
- [CUDA笔记](https://staskaer.github.io/2022/09/05/CUDA%E9%AB%98%E6%80%A7%E8%83%BD%E5%B9%B6%E8%A1%8C%E8%AE%A1%E7%AE%97-2/)
- [cublas](https://docs.nvidia.com/cuda/cublas/#)、[CUDALibrarySamples](https://github.com/NVIDIA/CUDALibrarySamples)

## CUDA基础编程
### 核函数（Kernel function）
- 1、核函数**在GPU上**进行**并行执行**
- 2、注意：
    - （1）限定词__global__ 修饰（可在void前后）
    - （2）返回值必须是void

**注意事项：**
- 1、核函数只能访问GPU内存
- 2、核函数不能使用变长参数
- 3、核函数不能使用静态变量
- 4、核函数不能使用函数指针
- 5、核函数具有异步性
- 6、其他：核函数不支持C++的iostream

### 线程模型
- 1、线程模型结构
- 2、线程组织管理
- 3、网格和线程块限制