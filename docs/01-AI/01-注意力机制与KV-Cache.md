# Transformer注意力机制：从Self-Attention到KV Cache

**结论先行**：注意力是一个可微分的查表操作——Q是查询、K是索引、V是内容，输出是按相似度加权的取值。自回归生成的瓶颈不在算力在显存带宽：每生成一个token都要重读全部历史token的K和V，KV Cache就是为避免重算而付出的显存代价。MHA→MQA→GQA→MLA的全部演进，都是在"缓存的显存账"和"模型质量"之间找更优点。

## 一、Q/K/V：一次可微分的查表

先看没有缓冲的版本。输入序列 $X \in \mathbb{R}^{n \times d}$，三个投影矩阵生成三种角色：

$$Q = XW_Q, \quad K = XW_K, \quad V = XW_V$$

注意力输出：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

三个角色的直觉对应：

| 角色 | 直觉 | 形状 |
|---|---|---|
| Q | "我要找什么" | n × d_k |
| K | "我这里有什么可被找到" | n × d_k |
| V | "被找到之后给出的实际内容" | n × d_v |

`softmax(QK^T)` 是一个 n×n 的相似度矩阵，每行是一个token对全部token的注意力分布；乘 V 就是按权重取内容。$\sqrt{d_k}$ 缩放的原因：$d_k$ 维点积的方差随维度线性增长，不缩放则softmax会被推入饱和区，梯度趋零。

关键性质：这个操作里没有任何"学习"发生在注意力本身——学习的全部在 $W_Q, W_K, W_V$ 三个投影里。注意力机制只是固定的、可微分的检索算子。

用PyTorch写出最小实现（32行内）：

```python
import torch
import torch.nn.functional as F

def attention(x, Wq, Wk, Wv):
    # x: (batch, seq, d_model)，权重: (d_model, d_head)
    Q, K, V = x @ Wq, x @ Wk, x @ Wv
    d_k = Q.size(-1)
    scores = Q @ K.transpose(-2, -1) / d_k ** 0.5   # (batch, seq, seq)
    weights = F.softmax(scores, dim=-1)
    return weights @ V                               # (batch, seq, d_head)
```

这8行就是注意力。剩下的一切——多头、缓存、近似——都是在它基础上做的工程。

## 二、多头：并行的多组查表

单头注意力只能学一种"检索模式"。多头做的事朴素到令人失望：把 $d_{model}$ 切成 h 份，每组独立跑一遍上面的查表，结果拼接后再线性融合。

```python
def multi_head_attention(x, Wq, Wk, Wv, Wo, n_heads):
    B, n, d = x.shape
    d_head = d // n_heads
    Q = (x @ Wq).view(B, n, n_heads, d_head).transpose(1, 2)  # (B, h, n, d_head)
    K = (x @ Wk).view(B, n, n_heads, d_head).transpose(1, 2)
    V = (x @ Wv).view(B, n, n_heads, d_head).transpose(1, 2)
    scores = Q @ K.transpose(-2, -1) / d_head ** 0.5          # (B, h, n, n)
    out = F.softmax(scores, dim=-1) @ V                       # (B, h, n, d_head)
    out = out.transpose(1, 2).reshape(B, n, d)
    return out @ Wo                                           # 输出融合
```

各头学到什么没有保证，但从可解释性工作看存在大致分工：有的头盯语法结构（主谓、依存），有的头做指代消解，有的头做局部平滑。多头不是深思熟虑的功能设计，是"多几组独立参数碰运气再融合"的暴力方案——但它有效。

计算账：scores 矩阵是 $h \times n \times n$。序列长度翻倍，prefill 的注意力计算量翻**四**倍——这是第一章之后所有长上下文优化的起点。

## 三、自回归生成的瓶颈：带宽，不是算力

生成第 t 个token时，模型手里已有前 t-1 个token。两件事必须发生：

1. **重读**：新token的Q要和全部历史K做点积——历史K、V必须整个读一遍；
2. **重算的浪费**：如果不缓存，历史token的K、V要重新前向计算——每个历史token的KV在之前的步骤里早已算过一次。

KV Cache 解决的是第2件：把每层每头的K、V留在显存里，每步只算新token的。代价是把第1件的读取量变成了常态负担。

这里有一个几乎所有直觉都会犯错的点——**decode阶段的瓶颈是显存带宽**。每生成一个token的计算量很小（一次矩阵-向量乘），但要读的KV Cache很大。算术强度（FLOPs/字节）低到算力单元大部分时间在等数据。这就是"推理比训练慢"的真实含义：不是单token更贵，而是每一步都被一次全量缓存读取拖着，无法用并行把等待摊薄。

实测口径：同型号硬件上，decode阶段的GPU计算单元利用率通常只有个位数到十几百分比——剩余时间都在搬运KV Cache和权重。这也是第2篇（批处理与量化）的伏笔：批处理提高的是每次搬运的摊薄率，量化砍的是搬运量。

## 四、KV Cache的显存账

把账算清楚，后面所有演进才有坐标。每个token的KV缓存：

$$\text{每token字节} = 2 \times L \times H_{kv} \times d_{head} \times b$$

（2=K和V各一份，L=层数，$H_{kv}$=KV头数，$d_{head}$=每头维度，b=精度字节数）

以Llama-2-7B规格（FP16）代入：32层 × 32头 × 128维 × 2字节 × 2 = **512KB/token**。

这个数字意味着什么：

| 上下文长度 | 单请求KV Cache |
|---|---|
| 4K tokens | 2 GB |
| 32K tokens | 16 GB |
| 128K tokens | 64 GB |

4K上下文就已经吃掉半张消费级显卡；128K上下文单请求就超过一张H100的显存。**长上下文的第一性约束不是注意力计算，是这条线性增长的显存账**（注意是线性——缓存随序列长度线性增长，prefill计算才是平方）。

## 五、MHA → MQA → GQA → MLA：砍缓存的三代方案

账里唯一能动的变量是 $H_{kv}$（层数、维度、精度各有更强的约束）。三代方案都从它下手：

**MQA（Multi-Query）**：$H_{kv}=1$——所有query头共享一对K/V头。缓存直接砍到 1/h（32头模型砍32倍），代价是质量损失明显：所有头共享同一份检索索引，表达力塌缩。

**GQA（Grouped-Query）**：折中——$H_{kv}=g$，每 g 个query头共享一对KV头。g=8 时缓存砍4倍，质量损失接近MHA。Llama 2 70B、Llama 3.x 全系采用GQA（32个query头、8个KV头）。GQA是当前开源模型的默认配置。

**MLA（Multi-head Latent Attention）**：DeepSeek V2/V3、Kimi K2采用的另一条路——不共享头，而是把K、V**联合压缩**进一个低秩latent向量，缓存里只存压缩态（外加一个为RoPE解耦的小向量），用时再展开。压缩率远超GQA：按已发表的架构分析，MLA对MHA的KV缓存压缩约93%；DeepSeek-V3的每token KV开销甚至低于参数量小一个量级的GQA模型。NeurIPS 2025的工作进一步给出迁移方案：同缓存开销下MLA表达力优于GQA，GQA checkpoint可转换为MLA。

三代方案的取舍逻辑是同一条：**KV头的减少/压缩省显存带宽，换来的是检索表达力的损失风险**。GQA靠"损失可忽略"立足；MLA靠"压缩本身可学习"反超。这就是2026年新模型普遍从GQA转向MLA的原因。

## 六、两个必须澄清的边界

**边界一：KV Cache不省计算，只省计算中的重复部分。** prefill（一次性读入prompt）阶段没有缓存可言，注意力是平方级计算，瓶颈在算力——FlashAttention解决的是这个阶段（通过分块计算让n×n矩阵不落显存）。decode阶段瓶颈在带宽。两个阶段、两种瓶颈、两套优化，混为一谈是这一领域最常见的概念错误。

**边界二：RoPE让缓存内容不可直接复用。** 旋转位置编码把位置信息旋转进K、V之后，缓存的是旋转后的值。想对已缓存的序列做位置外推或插入编辑，不能简单移动缓存——这正是"prompt缓存复用"类功能要求前缀严格一致的原因。

## 结尾

- 注意力=可微分查表，学习全在投影矩阵；
- prefill瓶颈在算力（平方注意力），decode瓶颈在带宽（全量KV读取）；
- KV显存 = 2 × 层数 × KV头数 × 头维 × 精度，随序列长度线性增长；
- MHA→MQA→GQA→MLA是同一条主线：动 $H_{kv}$，在带宽与表达力之间找更优点。

下一篇把带宽瓶颈接着算到底：量化、continuous batching与投机解码，同一个模型推理成本差10倍的位置。
