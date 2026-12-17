# batch size、吞吐、延迟和 GPU 利用率

> 阶段 1 · 第 4 篇

batch size 是连接"模型能跑"和"模型跑得快"的关键旋钮。这篇建立推理性能的核心直觉。

## 你会学到

- latency（延迟）和 throughput（吞吐）的区别
- 为什么 batch size 提高吞吐但增加延迟
- 为什么 batch size 增加显存占用
- GPU 为什么需要被"喂饱"，为什么模型在 GPU 上不代表利用率高

## 交付物

`experiments/matmul_benchmark.py`——用矩阵乘 benchmark 观察 batch size 变化：

```
batch = 1 → 8 → 32 → 64
```

对比维度：

- 单次耗时
- 每秒处理样本数
- 最大显存
- GPU 利用率

## 为什么这篇重要

写好了这篇，后面讲 continuous batching、prefill/decode、KV cache、vLLM 都会顺很多。
