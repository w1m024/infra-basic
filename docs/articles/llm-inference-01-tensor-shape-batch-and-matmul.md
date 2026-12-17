# Tensor shape、batch 和矩阵乘基础

> 阶段 1 · 第 1 篇

这一篇建立最基础的形状直觉：看懂 `x.shape = [batch_size, seq_len, hidden_size]` 这行输出到底在说什么。

## 你会学到

- Tensor 是什么，shape 怎么读
- batch dimension 是什么，为什么 LLM 推理里它总是第 0 维
- 矩阵乘的 shape 为什么重要
- `[batch, seq_len, hidden_size]` 在 LLM 语境下怎么理解

```python
# batch_size = 一次处理多少条请求
# seq_len    = 每条请求有多少 token
# hidden_size = 每个 token 的向量维度
x.shape = [batch_size, seq_len, hidden_size]
```

这篇不需要讲太多性能，重点是让读者建立起「shape = 计算规模」的直觉。

## 交付物

`experiments/shape_demo.py`——创建不同 shape 的 tensor，观察 shape 变化对内存占用的影响。
