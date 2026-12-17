# CUDA 异步、同步 benchmark 和 profiler

> 阶段 1 · 第 5 篇

很多人跑 benchmark 得出的数字是错的，因为不知道 CUDA 操作是异步的。这篇是从"会跑代码"到"会测代码"的关键。

## 你会学到

- 为什么 `time.time()` 直接测 CUDA 不准
- CUDA 操作为什么是异步的
- `torch.cuda.synchronize()` 的作用
- warmup 和多轮重复取平均的必要性
- `torch.profiler` 怎么看
- CPU time 和 CUDA time 的区别

## 交付物

`experiments/profiler_demo.py`——完整的 profiler 使用流程。

## 一个靠谱的 GPU benchmark 至少应该包含

```
1. warmup
2. synchronize
3. 多轮重复
4. 记录 dtype / shape / batch / device
5. 记录 max_memory_allocated
```

这篇是整个阶段 1 的收尾，也是进入阶段 2 Transformer 实现的前提。
