# pytorch框架学习

## 设计理念
- [pytorch计算框架设计](https://arxiv.org/abs/1912.01703)
- [pytorch 官网](https://pytorch.org/tutorials/recipes/recipes_index.html)

## 源码解读

![pytorch architecture](https://pica.zhimg.com/v2-605a05f1f00975aa4be845da20da66ae_r.jpg)

### References
- [一、整体预览](https://zhuanlan.zhihu.com/p/598044604)、[二、动态图原理](https://zhuanlan.zhihu.com/p/598291307)
- [blog about pytorch](http://blog.ezyang.com/category/pytorch/) [chinese version1](https://masutangu.com/2024/06/10/pytorch-code-2/) [chinese version2](https://mp.weixin.qq.com/s/8J-vsOukt7xwWQFtwnSnWw)
- [AI部署工程师的一些看源码技巧](https://zhuanlan.zhihu.com/p/409159571)、[各种姿势的debug(从python一路debug到C++](https://mp.weixin.qq.com/s?__biz=Mzg3ODU2MzY5MA==&mid=2247485771&idx=1&sn=90474511fcfaad7cc7f612e49064e996)、[一个Tensor的生命历程](https://zhuanlan.zhihu.com/p/348179896)

### 动态计算图(Eager Execution)
Pytorch的计算图由节点和边组成(DAG)，节点表示张量或者Function，边表示张量和Function之间的依赖关系，方向与前向相反。
Pytorch中的计算图是**动态图**。这里的动态主要有两重含义。
- 1、计算图的**正向传播是立即执行的**。无需等待完整的计算图创建完毕，每条语句都会在计算图中动态添加节点和边，并立即执行正向传播得到计算结果。
- 2、计算图在反向传播后立即销毁，下次调用需要重新构建计算图。如果在程序中使用了backward方法执行了反向传播，或者利用torch.autograd.grad方法计算了梯度，那么创建的计算图会被立即销毁，释放存储空间，下次调用需要重新创建。

#### 计算图中的Function
- 包含正向和反向的传播逻辑（可以通过继承torch.autograd.Function来创建这种支持反向传播的Function）

#### 反向传播
- 在调用.backward()处开始链式求导
- 如loss=c.sum(); loss.backward()，先loss对loss求导为1，在对c求偏导，即dloss=torch.tensor(1); dc=loss.grad_fn(dloss)
- optimizer.step()利用梯度、学习率等更新参数权重，注意利用optimizer.zero_grad()进行梯度清零，否则梯度累计
- 只会保留叶子节点梯度，叶子节点：用户创建且equires_grad=True，通过.is_leaf查看
- 非叶子节点，保留梯度：loss.retain_grad()，查看梯度：y1.register_hook(lambda grad: print('y1 grad: ', grad))

#### 计算图
- 可视化：可以利用 torch.utils.tensorboard 将计算图导出到 TensorBoard进行可视化

### 算子及dispatch机制
![eager dispatch](https://pic2.zhimg.com/v2-1f53a59d14fae27cf77b411eed1a2f55_1440w.jpg)

可以将Dispatch机制看做一个二维的表结构。其一个维度是各类设备（CPU、CUDA、XLA、ROCM等等），一个维度是各类算子（add、mul、sub等等）。
PyTorch提供了一套定义（def）、实现（impl）机制，可以实现某算子在某设备（dispatch key）的绑定，其中可以回退到默认naive实现即CPU。
![dispatch](http://blog.ezyang.com/img/pytorch-dispatcher/slide-14.png)

#### References
- http://blog.ezyang.com/2020/09/lets-talk-about-the-pytorch-dispatcher/

#### 算子operator（配合codegen模块生成）
![operator](https://picx.zhimg.com/v2-e155707449be355b828bfc1476c4b089_1440w.jpg)
- 前向算子：native_functions.yaml，调用流程dot举例：
![dot forward](https://pic3.zhimg.com/v2-26ec4784872665597ef20bbefeaaba58_1440w.jpg)
- 反向算子：derivatives.yaml，调用流程dot举例：
![dot backward](https://pica.zhimg.com/v2-a6e4ec36fd685300ac1c58d9db311de2_1440w.jpg)
