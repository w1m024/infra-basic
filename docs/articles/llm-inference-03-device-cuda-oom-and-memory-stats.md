# CPU/GPU device、CUDA OOM 和显存统计

> 阶段 1 · 第 3 篇

模型和输入必须在同一个 device 上才能计算，这是最容易忽略也最容易 OOM 的地方。这篇让读者真正理解显存不是一个抽象数字。

## 你会学到

- CPU tensor 和 GPU tensor 的区别
- `.to("cuda")` 到底做了什么
- 为什么模型和输入必须在同一个 device
- CUDA OOM 的常见原因和排查思路
- `torch.cuda.memory_allocated()` vs `nvidia-smi` 为什么数字不一样

## 交付物

`experiments/torch_memory.py`——完整实验流程：

```
1. 创建不同 shape 的 tensor
2. 切换不同 dtype
3. 放到 CPU / GPU
4. 观察 memory_allocated
5. 对比 nvidia-smi
```

核心结论：

> 显存 = tensor 数量 × 元素大小 × shape 规模
