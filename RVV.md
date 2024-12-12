
## References
- [The RISC-V Instruction Set Manual Volume II: Privileged Architecture](https://riscv.org/wp-content/uploads/2017/05/riscv-privileged-v1.10.pdf)
- [RVV spec](https://github.com/riscvarchive/riscv-v-spec/releases)
- [Xuantie+900+Series+RVV-0.7.1+Intrinsic+Manual](https://occ-oss-prod.oss-cn-hangzhou.aliyuncs.com/resource/1836682/1638774209491/Xuantie+900+Series+RVV-0.7.1+Intrinsic+Manual.pdf)

## important concepts
### VLEN（Vector Length）：

VLEN 是指一个向量寄存器的最大长度，通常表示为寄存器可以存储的元素的数量。
VLEN 的值由硬件架构决定，通常是 128 位、256 位或 512 位等，这意味着每个向量寄存器最多可以存储这些长度的数据。
例如，如果 VLEN 为 256 位，且每个向量元素是 32 位宽，那么每个寄存器最多可以存储 256/32 = 8 个元素。

### SLEN（Stride Length）：

SLEN 是指在执行向量计算时，向量元素在内存中的步长。
这意味着在执行向量操作时，每个元素之间的间隔（在内存中的偏移量）。在一些情况下，你可能需要处理不连续的内存块，而这个步长就决定了元素间的间隔。
SLEN 通常由指令中的操作数来控制。

### ELEN（Element Length）：

ELEN 是指每个向量元素的位宽。即每个元素占据多少位。
例如，如果 ELEN 为 32，那么每个向量元素是 32 位宽，可以表示一个 32 位整数或者一个 32 位浮点数等。ELEN 通常是硬件支持的数据类型的大小，可能为 8、16、32 或 64 位等。

### LMUL（Vector Register Grouping Factor）：

LMUL 表示向量寄存器的乘法因子，用来决定每个向量寄存器的规模。它指定了向量寄存器组的大小。
LMUL 影响了寄存器的长度和向量操作的并行性。通常，LMUL 取值为 1、2、4 或 8。例如：
LMUL = 1 表示每个向量寄存器包含一个完整的向量。
LMUL = 2 表示每个寄存器分成两部分，每部分包含原来一半的元素。
LMUL = 4 或 LMUL = 8 会进一步减少每个寄存器中的元素数量，以提高并行度。