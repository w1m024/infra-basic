# 为什么 LLM 推理要先学 PyTorch CUDA benchmark

> 阶段 0 · 导论

不是一上来就学 vLLM，也不是一上来就啃 Transformer 论文。这条路线的起点，是先搞懂 PyTorch 里的 tensor、dtype、显存和 profiling——因为它们是理解一切 LLM 推理工程的地基。

本文解释为什么阶段 1 的顺序是这样的，以及学完这 6 篇之后你会获得什么直觉。

## 你会建立的理解链

```
shape 决定计算规模
dtype 决定单个元素大小和计算类型
device 决定在哪里算
batch 决定吞吐、延迟、显存取舍
memory API 帮你观察显存
synchronize 让 benchmark 可信
profiler 帮你定位瓶颈
```

## 阶段 1 的三条线

看似都是 PyTorch 基础，实际暗含三条递进逻辑：

1. **Tensor / dtype / device 基础线**——数据长什么样、怎么存、在哪算
2. **显存 / OOM / batch 性能直觉线**——为什么 GPU 不是放上去就快
3. **benchmark / profiler 工程测量线**——怎么测才不会测错

## 这 6 篇的定位

| 篇 | 解释什么 | 交付物 |
| --: | :-- | :-- |
| 0 | 为什么学 | 本篇 |
| 1 | 数据长什么样 | shape demo |
| 2 | 数字怎么存 | dtype memory demo |
| 3 | 显存怎么占 | `torch_memory.py` |
| 4 | 性能怎么变 | `matmul_benchmark.py` |
| 5 | 结果怎么测 | `profiler_demo.py` |
