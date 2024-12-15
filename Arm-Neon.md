# ARM SIMD
ARM平台基于ARM v7-A架构的ARM Cortex-A系列处理器(Cortex-A5, Cortex-A7,Cortex-A8, Cortex-A9, Cortex-A15)上的NEON加速：
- 针对C/C++语言：循环展开等编译优化，-O2启用
- 针对NEON intrinsics：NEOM SIMD C/C++语言接口，针对架构启用V向量扩展，选择浮点处理器和ABI（application Binary Interface）接口类型
- 针对汇编语言：内联汇编，直接操作neon指令和寄存器
路线：了解相应编译优化=》使用intrinsic接口，学习对应汇编代码=》内联汇编，**在编译器汇编代码基础上**（否则可能反优化）学习并优化
## references
- [NEON Programmer's Guide](https://developer.arm.com/documentation/den0018/latest)
- [ARM Neon Intrinsics 学习指北：从入门、进阶到学个通透](https://cloud.tencent.com/developer/article/1814183)
## NEON 介绍
ARM NEON 是 ARM 架构的一种 SIMD（Single Instruction, Multiple Data）扩展，旨在加速多媒体、数字信号处理（DSP）、图像处理、音视频编解码、加密算法等高并发计算任务。NEON 是 ARMv7 （ARMv7-A只支持单精度，32x64-bit寄存器；Armv8-A AArch64支持双精度，32x128-bit寄存器，针对浮点操作的Vector Floating Point，VFP）及之后版本的处理器的标准扩展，广泛用于智能手机、嵌入式设备、平板电脑以及其他移动设备中，尤其是处理需要并行化的计算密集型应用时，它能显著提高性能。
1. **SIMD (Single Instruction, Multiple Data)**  
   - **定义**：NEON 是一种 **SIMD**（单指令多数据）架构，它能够同时对多个数据元素执行相同的操作。例如，可以同时对多个像素进行加法或乘法运算。
   - **作用**：通过并行处理数据，显著提高运算速度，尤其在多媒体、视频编解码、图像处理等应用中非常有用。

2. **NEON 寄存器**  
   - **定义**：NEON 使用专门的寄存器来存储向量数据，这些寄存器通常用于处理多个数据元素。
   - **作用**：NEON 寄存器组包含了 128 （Q字母）或 64（D字母） 位宽的寄存器，可以存储多个 8 位、16 位、32 位、64 位整数或浮点数据。
   - **例子**：  
     - **Q0-Q15**：128 位宽的 NEON 寄存器，用于存储 8 位、16 位、32 位、64 位的数据（整数或浮点数）。  
     - **D0-D15**：64 位宽的 NEON 寄存器，也用于存储 64 位数据。

3. **向量和标量操作**  
   - **定义**：NEON 支持对向量（多个元素）和标量（单个元素）进行操作。
   - **作用**：标量操作是普通的逐元素操作，而向量操作则允许一次性处理多个数据元素。
   - **例子**：  
     - `vadd.f32`：向量浮点加法操作。
     - `vadd.i32`：向量整数加法操作。

4. **NEON 数据类型**  
   - **定义**：NEON 支持多种数据类型，包括整数、浮点数、双精度浮点数和混合类型数据。
   - **作用**：不同的数据类型适应不同的应用需求，如 8 位整数、32 位浮点数等。
   - **例子**：
     - **i8, i16, i32, i64**：不同宽度的整数类型。
     - **f32, f64**：浮点数类型，支持单精度和双精度浮点数。

5. **NEON 指令集**  
   - **定义**：NEON 提供了一组专门的指令来处理数据并执行并行计算。NEON 指令包括加法、乘法、减法、移位、汇聚（归约）、比较、选择、数据类型转换等。
   - **作用**：这些指令能够加速处理向量数据，尤其是应用于图像处理、音频处理、视频编解码、加密算法等领域。
   - **例子**：
     - **vadd**：向量加法指令。
     - **vmul**：向量乘法指令。
     - **vsub**：向量减法指令。
     - **vmax**：向量最大值选择指令。

6. **扩展数据类型**  
   - **定义**：NEON 提供了扩展数据类型的支持，如高/低16位扩展、饱和算术、向量数据类型转换等。
   - **作用**：这种扩展数据类型用于在计算过程中执行高效的数据操作和转换，避免数据溢出或精度丢失。
   - **例子**：
     - **vshl**：向左移位操作。
     - **vqadd**：饱和加法指令，防止数据溢出。

7. **数据载入和存储指令**  
   - **定义**：NEON 提供了一些专门的加载（load）和存储（store）指令，用于从内存中加载数据到寄存器，或将寄存器中的数据存储回内存。
   - **作用**：这些指令能够优化内存访问，支持从多个内存地址加载和存储数据。
   - **例子**：
     - `vld1`：加载向量数据指令。
     - `vst1`：存储向量数据指令。

8. **数据汇聚和归约操作**  
   - **定义**：NEON 提供了对向量数据的汇聚（归约）操作，例如求和、最大值、最小值等。
   - **作用**：这些操作通常用于计算总和、平均值、最大值等统计量，广泛应用于信号处理和数据分析中。
   - **例子**：
     - **vaddv**：对向量元素进行加法归约，返回所有元素的和。
     - **vmaxv**：对向量元素进行最大值归约，返回最大值。

9. **条件执行**  
   - **定义**：NEON 支持条件执行，通过设置条件码（flags），可以对某些指令的执行进行条件限制。
   - **作用**：可以根据特定的条件执行指令，避免不必要的计算，提高性能。
   - **例子**：
     - `vsel`：根据掩码（mask）选择性地执行指令。

10. **SIMD 聚合指令（广播操作）**  
   - **定义**：NEON 支持广播操作，允许单一标量值扩展到整个向量中。广播操作使得标量与向量的数据处理更加简便。
   - **作用**：通过广播操作，标量可以与向量中的每个元素进行计算，提高了指令的灵活性。
   - **例子**：
     - `vdup`：将一个标量值复制到整个向量中。

11. **NEON 浮点数运算**  
   - **定义**：NEON 支持单精度浮点数和双精度浮点数的运算，符合 IEEE 754 标准。
   - **作用**：这些浮点数运算指令可用于科学计算、图像处理等应用。
   - **例子**：
     - **vadd.f32**：单精度浮点数向量加法。
     - **vmul.f32**：单精度浮点数向量乘法。

12. **数据类型转换**  
   - **定义**：NEON 支持多种类型之间的转换操作，如浮点与整数类型之间的转换。
   - **作用**：这种转换对于不同数据类型之间的运算非常重要，可以确保类型匹配并避免数据丢失。
   - **例子**：
     - **vcvt.f32.s32**：将 32 位整数转换为 32 位单精度浮点数。
     - **vcvt.s32.f32**：将 32 位单精度浮点数转换为 32 位整数。

13. **向量掩码**  
   - **定义**：NEON 支持通过掩码控制哪些向量元素应该被操作。掩码机制允许在处理多个数据时根据特定条件选择性地操作某些元素。
   - **作用**：掩码可以控制并行操作的粒度，提高计算的灵活性。
   - **例子**：
     - **vmla**：向量乘加指令，根据掩码控制哪些元素参与计算。

## NEON Intrinsic
兼容armv7和v8，所以不同架构之间迁移方便，不需要改代码
### References
- [NEON-Intrinsics](https://developer.arm.com/documentation/den0018/a/NEON-Intrinsics/Introduction)
- [Neon Programmer Guide for Armv8-A Coding for Neon](https://developer.arm.com/documentation/102159/0400)
- [intrinsics检索](https://developer.arm.com/architectures/instruction-sets/intrinsics/)，用来查看接口和支持架构
- [numpy simd](https://github.com/numpy/numpy/tree/main/numpy/_core/src/common/simd)

### 数据和计算指令类型的格式
1、向量数据类型格式：`<type><size>x<number of lanes>_t`
比如`float32x4_t`，<type>=float,<size>=32,<number of lanes>=4
向量数据类型：
![neon dataType](https://pic1.zhimg.com/v2-53f52ab7f2ed4bc036da228b1c55d49e_1440w.jpg)
2、向量数组类型：`<type><size>x<number of lanes>x<length of array>_t`
比如
`struct int16x4x2_t
{
int16x4_t val[2];
};`
向量指令格式：`<opname><flags>_<type>`
比如`vmulq_f32`，<opname>=vmul，<flags>=q,<type>=f32

### Note
- 普通计算逻辑考虑优化编译器优化、类型量化等
- **循环一**般用do-while的形式
- 对于**填不满指定寄存器**的解决方法： leftovers
- 使用 NEON 的**广播操作**，避免显示复制数据
- 使用 NEON 的**饱和操作**，避免数据溢出
- 利用数据**类型转换**操作，并合理进行量化

### 计算机组成结构运行相关（通用）
**并行**
- 充分利用计算机流水线：去除数据依赖
- 逻辑操作代替分支选择（分支预测）
- 数据预加载（预取/并行）

**资源利用**
- 充分利用寄存器资源，分块处理数据
- 内存合理对齐分配，按对应寄存器长度读取
- 多线程处理，如OpenMP（并行/数据共享）
- 利用数据连续特性、利用cache

## NEON 汇编
可用`__aarch64__`宏区分是armv8，否则armv7，针对性编写代码

### References
- [移动端arm cpu优化学习笔记第4弹--内联汇编入门](https://zhuanlan.zhihu.com/p/143328317)

### arm 内联汇编使用
arm内联汇编的一般格式，[detail](https://gcc.gnu.org/onlinedocs/gcc/Using-Assembly-Language-with-C.html#Using-Assembly-Language-with-C)
``` C
__asm__ qualifiers ( 
    
    // 汇编代码部分
    
    : OutputOperands //在内联汇编代码中被修改的变量列表
    : InputOperands  //在内联汇编代码中用到的变量列表
    : Clobbers       //在内联汇编代码中用到的寄存器列表
);
```
### Note
- 先写intrinsic代码反汇编，学习编译器优化后的汇编代码，再优化
- 重点关注指令流水线排布，避免CPU的**Hazard**
