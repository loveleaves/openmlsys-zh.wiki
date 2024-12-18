# Message Passing Interface (MPI)

## 介绍
- MPI，Message Passing Interface，消息传递接口，主要用于进程间的消息传递（或数据传递）
- 是一种库描述，不是语言
- 是一种标准或规范，不是具体的实现（如Intel MPI，OpenMPI等）
- 是一种消息传递编程模型，并成为这种编程模型的代表和事实上的标准。
- 并行效率不降反增（加速比下降）：负载不均衡、并行粒度的选择
- MPI四类通讯模式
- 逻辑进程排列：MPI虚拟进程拓扑

## References
- [mpi tutorial](https://hpc-tutorials.llnl.gov/mpi/), [github](https://github.com/LLNL/hpc-tutorials)
- [OMP、MPI培训文档](https://hpc-sjtu.github.io/HPC_Start_Guide/%E5%B9%B6%E8%A1%8C%E8%AE%A1%E7%AE%97/openmp%E3%80%81mpi%E5%9F%B9%E8%AE%AD/#openmp)
- [并行程序设计导论](https://github.com/apachecn/huazhang-cs-books/blob/master/%E5%B9%B6%E8%A1%8C%E7%A8%8B%E5%BA%8F%E8%AE%BE%E8%AE%A1%E5%AF%BC%E8%AE%BA.pdf)