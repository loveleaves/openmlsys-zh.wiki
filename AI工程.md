# AI工程

> https://www.zhihu.com/question/26754848

## ML Architecture

![Interface](https://openmlsys.github.io/_images/framework-architecture.png)

### 编程接口

- [pybind](https://pybind11.readthedocs.io/en/latest/basics.html#creating-bindings-for-a-simple-function)
- ctypes

### Computational Graph (计算图)

计算图由**基本数据结构张量**（Tensor）和**基本运算单元算子**（operator）构成。在计算图中通常使用节点来表示算子，节点间的有向边（Directed Edge）来表示张量状态，同时也描述了计算间的依赖关系，通常为有向无环图DAG。

![基于计算图的架构](https://openmlsys.github.io/_images/graph.png)

**计算图**是机器学习框架的核心理念之一，了解主流机器学习框架的设计思想，有助于深入掌握这一概念，建议阅读 [TensorFlow 设计白皮书](https://arxiv.org/abs/1603.04467)、 [PyTorch计算框架设计论文](https://arxiv.org/abs/1912.01703)。

图外控制流直接使用前端语言控制流，熟悉编程语言即可掌握这一方法，而**图内控制流**则相对较为复杂，建议阅读[TensorFlow控制流](http://download.tensorflow.org/paper/white_paper_tf_control_flow_implementation_2017_11_1.pdf)论文。

**动态图和静态图**设计理念与实践，建议阅读[TensorFlow Eager 论文](https://arxiv.org/pdf/1903.01855.pdf)、[TensorFlow Eager Execution](https://tensorflow.google.cn/guide/eager?hl=zh-cn)示例、[TensorFlow Graph](https://tensorflow.google.cn/guide/intro_to_graphs?hl=zh-cn)理念与实践、[MindSpore动静态图](https://www.mindspore.cn/docs/programming_guide/zh-CN/r1.6/design/dynamic_graph_and_static_graph.html)概念。

**Torch JIT**

- https://github.com/louis-she/torchscript-demos
- https://zhuanlan.zhihu.com/p/370455320
- pytorch2.0新特性：https://www.bilibili.com/video/BV1p84y1675B
- [pytorch计算图例子](https://jackiexiao.github.io/eat_pytorch_in_20_days/2.%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5/2-3%2C%E5%8A%A8%E6%80%81%E8%AE%A1%E7%AE%97%E5%9B%BE/)
- [How Computational Graphs are Constructed in PyTorch](https://pytorch.org/blog/computational-graphs-constructed-in-pytorch/)

## AI编译器和前端技术

**编译器前端基础结构**

![编译器前端基础结构](https://openmlsys.github.io/_images/%E7%BC%96%E8%AF%91%E5%99%A8%E5%89%8D%E7%AB%AF%E5%9F%BA%E7%A1%80%E6%9E%B6%E6%9E%84.svg)
- 传统编译器：[video](https://www.bilibili.com/video/BV1D84y1y73v)
- AI编译器: [summary](https://www.bilibili.com/opus/752127856955359361?from=readlist)、[video](https://space.bilibili.com/517221395/search/video?keyword=%E7%BC%96%E8%AF%91%E5%99%A8)
- [AI System](https://chenzomi12.github.io/03Compiler03Frontend/01Introduction.html)
- [机器学习编译](https://mlc.ai/zh/chapter_introduction/index.html)
- [LLVM写个简易编译器1](https://blog.csdn.net/universsky2015/article/details/120559017)、[LLVM写个简易编译器2](https://zhuanlan.zhihu.com/p/407854583)

### 主流编译器LLVM
- [Getting Started with LLVM Core Libraries](https://getting-started-with-llvm-core-libraries-zh-cn.readthedocs.io/zh-cn/latest/index.html)
- [用LLVM开发新语言](https://llvm-tutorial-cn.readthedocs.io/en/latest/index.html)
- [LLVM写个简易编译器1](https://blog.csdn.net/universsky2015/article/details/120559017)、[LLVM写个简易编译器2](https://zhuanlan.zhihu.com/p/407854583)

## 编译器后端和运行时

**编译器后端总体架构简图**

![编译器后端总体架构简图](https://openmlsys.github.io/_images/compiler-backend-architecture.png)

## 硬件加速器

### 算子编译器
当前业界的算子编译器/编译框架主要有
- TVM/Ansor [[Zheng et al., 2020]](https://openmlsys.github.io/chapter_accelerator/summary.html#zheng2020ansor)
- MLIR [[Lattner et al., 2020]](https://openmlsys.github.io/chapter_accelerator/summary.html#lattner2020mlir)
- 华为昇腾芯片上的TBE/AKG [[Zhao et al., 2021]](https://openmlsys.github.io/chapter_accelerator/summary.html#zhao2021akg)
- [加速器实践](https://openmlsys.github.io/chapter_accelerator/accelerator_practise.html)

## 数据处理框架

**数据模块的核心组件**

![数据模块的核心组件](https://openmlsys.github.io/_images/pipeline.png)

**模块设计重点**
- 易用性
- 高效性
- 保序性

## 模型部署

## 分布式训练

## 进阶：

- [华盛顿大学 Deep Learning Systems](http://dlsys.cs.washington.edu/)，机器学习程序的编译过程,Apache TVM深度学习编译器
- [AI Systems 微软亚洲研究院](https://github.com/microsoft/AI-System)