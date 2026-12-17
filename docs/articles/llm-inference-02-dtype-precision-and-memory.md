# dtype：fp32、fp16、bf16、int8、fp8 与显存

> 阶段 1 · 第 2 篇

一个参数占几个字节，直接决定了模型能不能放进显卡。这篇讲清楚不同精度格式的直觉。

## 你会学到

- fp32 / fp16 / bf16 / int8 / fp8 各占多少字节
- 为什么 fp16/bf16 能省一半显存
- 为什么 int8/fp8 更省，但不是无脑更好
- 为什么 LLM 推理常用 bf16/fp16

```
7B 参数模型：
fp32  ≈ 28 GB
fp16/bf16 ≈ 14 GB
int8  ≈ 7 GB
```

这篇会引出量化的概念，但不展开量化算法本身。

## 交付物

`experiments/dtype_memory_demo.py`——用同一 tensor 切换不同 dtype，观察显存占用变化。
