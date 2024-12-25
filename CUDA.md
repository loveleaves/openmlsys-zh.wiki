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

## CUDA基础编程框架
单文件example.cu编程框架
```c++
header inclusion
const or macro definition
declarations of C++ functions and CUDA kernels

int main()
{
    allocate host and device memory
    initialize data in host memory
    transfer data from host to device
    launch (call) kernel to do calculations in the device
    transfer data from device to host
    free host and device memory
}

definitions of C++ functions and CUDA kernels
```
编译指令
```
nvcc -arch=sm_XY -code=compute_XY -o example example.cu
```
### GPU设备设置
- 1、获取GPU设备数量
```
int iDeviceCount = 0;
cudaGetDeviceCount(&iDeviceCount);
```
- 2、设置GPU执行时使用的设备
```
int iDev = 0;
cudaSetDevice(iDev)
```
### 内存管理
主设内存管理
**Note**：GPU内存管理runtime接口传入的是**双重指针**。
- 内存分配：malloc、cudaMalloc
- 数据传递：memcpy、cudaMemcpy
- 内存初始化：memset、cudaMemset
- 内存释放：free、cudaFree

主设内存传递
```
cudaError_t cudaMemcpy(dst, src, count, kind);
```
枚举类型kind可取值：
- cudaMemcpyHostToHost，表示从主机复制到主机。
- cudaMemcpyHostToDevice，表示从主机复制到设备。
- cudaMemcpyDeviceToHost，表示从设备复制到主机。
- cudaMemcpyDeviceToDevice，表示从设备复制到设备。
- cudaMemcpyDefault，表示根据指针dst和src所指地址自动判断数据传输的方向。这要求系统具有统一虚拟寻址（unifiedvirtualaddressing）的功能（要求64位的主机）。

### 核函数（Kernel function）
- 1、核函数**在GPU上**进行**并行执行**
- 2、注意：
    - （1）限定词__global__ 修饰（可在void前后）
    - （2）返回值必须是void
    - （3）对于N是非blockSize整数倍时，必要时添加if，即使导致条件分支

**注意事项：**
- 1、核函数只能访问GPU内存
- 2、核函数不能使用变长参数
- 3、核函数不能使用静态变量
- 4、核函数不能使用函数指针
- 5、核函数具有异步性
- 6、其他：核函数不支持C++的iostream

### 自定义设备函数
- 用__global__修饰的函数称为核函数，一般由主机调用，在设备中执行。如果使用动态并行，则也可以在核函数中调用自己或其他核函数。
- 用__device__修饰的函数叫称为设备函数，只能被核函数或其他设备函数调用，在设备中执行。
- 用__host__修饰的函数就是主机端的普通C++函数，在主机中被调用，在主机中执行。对于主机端的函数，该修饰符可省略。之所以提供这样一个修饰符，是因为有时可以用__host__和__device__同时修饰一个函数，使得该函数既是一个C++中的普通函数，又是一个设备函数。这样做可以减少冗余代码。编译器将针对主机和设备分别编译该函数。
- 不能同时用__device__和__global__修饰一个函数，即不能将一个函数同时定义为设备函数和核函数。
- 也不能同时用__host__和__global__修饰一个函数，即不能将一个函数同时定义为主机函数和核函数。

### 线程模型
- 1、线程模型结构
- 2、线程组织管理
- 3、网格和线程块限制

## CUDA错误检查
### 运行时错误检测
所有CUDA运行时API函数都是以cuda为前缀的，而且都有一个类型为cudaError_t的返回值，代表了一种错误信息。只有返回值为cudaSuccess时才代表成功地调用了API函数。

## 获得GPU加速的关键
### CUDA事件计时
```
cudaEvent_t start, stop;
CHECK(cudaEventCreate(&start));
CHECK(cudaEventCreate(&stop));
CHECK(cudaEventRecord(start));
cudaEventQuery(start); // 此处不能用 CHECK 宏函数，对处于TCC 驱动模式的 GPU 来说可以省略，但对处于 WDDM 驱动模式的GPU来说必须保留。

需要计时的代码块

CHECK(cudaEventRecord(stop));
CHECK(cudaEventSynchronize(stop));
float elapsed_time;
CHECK(cudaEventElapsedTime(&elapsed_time, start, stop));
printf("Time = %g ms.\n", elapsed_time);
CHECK(cudaEventDestroy(start));
CHECK(cudaEventDestroy(stop));
```

### 程序性能分析
Nsight Compute，详见tools.md

### 影响GPU加速的关键因素
- 数据传输的比例：主设数据传输
- 算术强度（arithmeticintensity）：计算相比于数据传输耗时的占比
- 并行规模：数据规模要尽量匹配SM等计算资源

因此, 在编写与优化CUDA程序时，一定要想方设法（主要是指仔细设计算法）做到以下几点
- 减少主机与设备之间的数据传输。
- 提高核函数的算术强度。
- 增大核函数的并行规模。

### CUDA中的数学函数库
> https://docs.nvidia.com/cuda/cuda-math-api/

1. 单精度浮点数内建函数和数学函数（singleprecisionintrinsics and math functions）。使用该类函数时不需要包含任何额外的头文件。
2. 双精度浮点数内建函数和数学函数（doubleprecisionintrinsicsandmathfunctions）。使用该类函数时不需要包含任何额外的头文件。
3. 半精度浮点数内建函数和数学函数（halfprecisionintrinsicsandmathfunctions）。使用该类函数时需要包含头文件<cuda_fp16.h>。
4. 整数类型的内建函数（integerintrinsics）。使用该类函数时不需要包含任何额外的头文件。
5. 类型转换内建函数（typecasting intrinsics）。使用该类函数时不需要包含任何额外的头文件。
6. 单指令-多数据内建函数（SIMDintrinsics）。使用该类函数时不需要包含任何额外的头文件。