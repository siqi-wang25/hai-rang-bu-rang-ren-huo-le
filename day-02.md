[← Back to the notebook](./README.md) · [中文版](#中文笔记)

# Day 2 — Why Do We Multiply Rows by Columns?

Adding matrices feels obvious. I add entries in matching positions. Then multiplication comes along and suddenly I have to read across one matrix, down the other, multiply in pairs, and add everything up.

**If nobody had taught me that rule, could I have come up with it myself?**

## 1. Suppose matrices haven't been invented yet

Start with two numbers $x$ and $y$. Use them to calculate two intermediate values.

$$
\begin{cases}
u=2x+3y \\
v=4x+5y
\end{cases}
$$

Now use those values to calculate two more.

$$
\begin{cases}
p=6u+7v \\
q=8u+9v
\end{cases}
$$

Can I skip $u$ and $v$ and go straight from $(x,y)$ to $(p,q)$? A little substitution does the trick.

$$
\begin{aligned}
p &= 6(2x+3y)+7(4x+5y) \\
  &= (6\times2+7\times4)x+(6\times3+7\times5)y \\
  &= 40x+53y, \\[4pt]
q &= 8(2x+3y)+9(4x+5y) \\
  &= 52x+69y.
\end{aligned}
$$

Keep just the coefficients. With column vectors, the first transformation sits on the right, closest to the input.

$$
\underbrace{\begin{bmatrix}6&7\\8&9\end{bmatrix}}_{A}
\underbrace{\begin{bmatrix}2&3\\4&5\end{bmatrix}}_{B}
=
\underbrace{\begin{bmatrix}40&53\\52&69\end{bmatrix}}_{C}
$$

Look at the first row of the answer. The $6$ and $7$ stay put because we're still calculating $p$. To find the coefficient of $x$, we pick out $2$ and $4$. To find the coefficient of $y$, we pick out $3$ and $5$.

**I just multiplied two matrices using nothing more than substitution and collecting like terms.**

## 2. Where did the 40 come from?

Draw the same equations as a neural network with two linear layers, no biases, and no activation functions.

```mermaid
flowchart LR
    x((x)) -->|2| u((u))
    y((y)) -->|3| u
    x -->|4| v((v))
    y -->|5| v
    u -->|6| p((p))
    v -->|7| p
    u -->|8| q((q))
    v -->|9| q
```

Hold $y$ fixed and increase $x$ by one. How much does $p$ change?

| Path | Contribution to the change in $p$ |
| --- | ---: |
| $x \to u \to p$ | $2 \times 6 = 12$ |
| $x \to v \to p$ | $4 \times 7 = 28$ |
| **Total** | **40** |

**Multiply the weights along each path. Add the contributions across paths.**

For $C=AB$, this gives the familiar formula.

$$
\boxed{C_{ij}=\sum_k A_{ik}B_{kj}}
$$

Start at input $j$, pass through intermediate node $k$, and finish at output $i$. The sum runs over every possible intermediate node.

The same argument works for a hundred linear layers.

$$
y=W_{100}W_{99}\cdots W_2W_1x=Wx
$$

Adding biases still leaves us with a single affine map $Wx+b$. To represent a nonlinear function, the network needs some nonlinear operation.

## 3. Why a row on the left and a column on the right?

Imagine three inputs, four hidden units, and two outputs.

$$
\mathbb{R}^3 \xrightarrow{B} \mathbb{R}^4 \xrightarrow{A} \mathbb{R}^2
$$

$$
\underbrace{A}_{2\times4}\underbrace{B}_{4\times3}
=\underbrace{C}_{2\times3}
$$

Pick one input $j$ and one output $i$.

- **Column $j$ of $B$** tells me how that input changes each of the four hidden units.
- **Row $i$ of $A$** tells me how each of those four units contributes to that output.

The two 4s refer to the very same four units. Pair up the weights that belong to the same unit, then add. That's the dot product.

## 4. Why does order matter?

For a fresh example, let $A$ double horizontal distances and let $B$ rotate the plane counterclockwise by 90 degrees.

$$
A=\begin{bmatrix}2&0\\0&1\end{bmatrix},
\qquad B=\begin{bmatrix}0&-1\\1&0\end{bmatrix}
$$

Follow the tip of an arrow starting at $(1,0)$.

| Product | First step | Second step |
| --- | --- | --- |
| $AB$ | Rotate to $(0,1)$ | Stretch horizontally. It stays at $(0,1)$. |
| $BA$ | Stretch to $(2,0)$ | Rotate to $(0,2)$. |

In the first case, the arrow is already vertical when the horizontal stretch happens. In the second, it doubles in length before it turns.

$$
AB=\begin{bmatrix}0&-2\\1&0\end{bmatrix},
\qquad BA=\begin{bmatrix}0&-1\\2&0\end{bmatrix}
$$

One arrow landing in two different places is enough to prove $AB\ne BA$.

## 5. What if I just multiply matching entries?

I can. That's the **Hadamard product**.

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}
\odot
\begin{bmatrix}e&f\\g&h\end{bmatrix}
=
\begin{bmatrix}ae&bf\\cg&dh\end{bmatrix}
$$

| Operation | PyTorch | What it computes |
| --- | --- | --- |
| Matrix product | `A @ B` | Composition of two linear maps |
| Hadamard product | `A * B` | Products of matching entries for equal shapes |
| Outer product | `torch.outer(a, b)` | All pairwise products of two vectors |
| Dot product | `torch.dot(a, b)` | Sum of matching products of two real vectors |

So what makes the row-by-column rule inevitable? I want a single matrix $C$ that does exactly what applying $B$ and then $A$ would do, for **every** input.

$$
\boxed{Cx=A(Bx)\quad\text{for all }x}
$$

Try the standard basis vector $e_j$, with a single 1 in position $j$ and zeros everywhere else. Multiplying by it picks out a column.

$$
Ce_j=A(Be_j)
$$

The left side is column $j$ of $C$. The right side applies $A$ to column $j$ of $B$. That determines every column of $C$, so there is exactly one possible answer.

Back in the opening example, set $x=1$ and $y=0$. The intermediate values are $(2,4)$ and the outputs are $(40,52)$. There's the entire first column.

---

## 中文笔记

### Day 2 · 矩阵乘法为什么偏偏要这样算？

矩阵加法是对应位置相加，凭什么到了乘法，就突然变成了**左边取一行，右边取一列，对应相乘再求和？**

假如从来没人教过我这条规则，我能自己把它推出来吗？

### 一、假设世界上还没有矩阵

我们只有两个变量 $x,y$，先算出 $u,v$，再用它们算出 $p,q$。

$$
\begin{cases}
u=2x+3y\\
v=4x+5y
\end{cases}
\qquad
\begin{cases}
p=6u+7v\\
q=8u+9v
\end{cases}
$$

能不能跳过中间变量，直接从 $x,y$ 算出 $p,q$？

当然可以，代入就好了。

$$
\begin{aligned}
p&=6(2x+3y)+7(4x+5y)\\
&=(6\times2+7\times4)x+(6\times3+7\times5)y\\
&=40x+53y,\\[4pt]
q&=8(2x+3y)+9(4x+5y)\\
&=52x+69y.
\end{aligned}
$$

现在把变量全部省略，只写系数。这里用列向量，先做的变换写在右边，离输入最近。

$$
\begin{bmatrix}6&7\\8&9\end{bmatrix}
\begin{bmatrix}2&3\\4&5\end{bmatrix}
=
\begin{bmatrix}40&53\\52&69\end{bmatrix}
$$

盯着结果的第一行看。因为一直在算 $p$，所以 $6$ 和 $7$ 没变。找 $x$ 的系数时，取出 $2$ 和 $4$，算出 $40$。换成找 $y$ 的系数，就取出 $3$ 和 $5$，算出 $53$。

**你甚至还没有学习矩阵乘法，就已经自然而然地使用了矩阵乘法。**

整个过程只用到了初中数学里的代入消元、展开括号、合并同类项。

### 二、从神经网络看，40 究竟是怎么来的？

把刚才的方程画成一个没有偏置、没有激活函数的两层线性网络。

```mermaid
flowchart LR
    x((x)) -->|2| u((u))
    y((y)) -->|3| u
    x -->|4| v((v))
    y -->|5| v
    u -->|6| p((p))
    v -->|7| p
    u -->|8| q((q))
    v -->|9| q
```

保持 $y$ 不变，让 $x$ 增加 1，最终的 $p$ 会增加多少？

| 路径 | 对 $p$ 增量的贡献 |
| --- | ---: |
| $x \rightarrow u \rightarrow p$ | $2\times6=12$ |
| $x \rightarrow v \rightarrow p$ | $4\times7=28$ |
| **合计** | **40** |

**沿着一条路径，权重相乘。不同路径之间，贡献相加。**

这就是矩阵乘法。记 $C=AB$，那么

$$
\boxed{C_{ij}=\sum_k A_{ik}B_{kj}}
$$

从输入 $j$ 出发，经过中间节点 $k$，到达输出 $i$。把每一个可能的中间节点都走一遍，贡献加起来就是 $C_{ij}$。

现在再想想，假如没有任何非线性运算，堆一百层无偏置的 Linear 会怎么样？

$$
y=W_{100}W_{99}\cdots W_2W_1x=Wx
$$

一百层仍然可以合并为一个线性变换。即使每层都加上偏置，最后也只能得到一个仿射变换 $Wx+b$。这就是为什么网络要表达非线性函数，得在某个环节引入非线性运算。

### 三、为什么必须是左行乘右列？

假设有 3 个输入、4 个中间节点、2 个输出。

$$
\mathbb R^3 \xrightarrow{B} \mathbb R^4 \xrightarrow{A} \mathbb R^2
$$

$$
\underbrace{A}_{2\times4}\underbrace{B}_{4\times3}
=\underbrace{C}_{2\times3}
$$

现在只关心一个输入 $j$ 对一个输出 $i$ 的影响。

- $B$ 的第 $j$ **列**，记录这个输入如何影响全部 4 个中间节点。
- $A$ 的第 $i$ **行**，记录这 4 个中间节点如何影响这个输出。

中间的两个 4 指的是**同一批节点**。把经过同一个节点的两段权重配对相乘，再把四条路径的贡献加起来，恰好就是这一行与这一列的点积。

### 四、从几何角度看，为什么顺序会影响结果？

换个例子。让 $A$ 把水平方向拉长到原来的两倍，让 $B$ 把平面逆时针旋转 90 度。

$$
A=\begin{bmatrix}2&0\\0&1\end{bmatrix},
\qquad B=\begin{bmatrix}0&-1\\1&0\end{bmatrix}
$$

想象一支从原点指向 $(1,0)$ 的箭头。我们只看箭头尖的位置。

| 乘积 | 第一步 | 第二步 |
| --- | --- | --- |
| $AB$ | 先旋转，到了 $(0,1)$ | 再水平拉伸，仍在 $(0,1)$ |
| $BA$ | 先水平拉伸，到了 $(2,0)$ | 再旋转，到了 $(0,2)$ |

先旋转的话，等到水平拉伸时，箭头已经竖起来了，根本拉不长。先拉伸的话，箭头在转过去之前就已经长了一倍。

$$
AB=\begin{bmatrix}0&-2\\1&0\end{bmatrix},
\qquad BA=\begin{bmatrix}0&-1\\2&0\end{bmatrix}
$$

同一支箭头落在了两个不同的地方。只凭这一个例子，就能看出矩阵乘法一般不满足交换律。

### 五、那我偏要对应位置相乘，不行吗？

完全可以。这种运算叫作 **Hadamard Product（哈达玛积）**。

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}
\odot
\begin{bmatrix}e&f\\g&h\end{bmatrix}
=
\begin{bmatrix}ae&bf\\cg&dh\end{bmatrix}
$$

| 运算 | PyTorch | 数学意义 |
| --- | --- | --- |
| 普通矩阵乘法 | `A @ B` | 线性变换的复合 |
| 哈达玛积 | `A * B` | 同形矩阵的对应元素相乘 |
| 外积 | `torch.outer(a, b)` | 两个向量的元素两两相乘，排成矩阵 |
| 点积 | `torch.dot(a, b)` | 两个等长实向量的对应元素相乘再求和 |

所以，最初那个“为什么非要这么算”的问题，还差最后一步。

我希望有一个矩阵 $C$，对**任意输入**都能一步做完先做 $B$、再做 $A$ 的事。

$$
\boxed{Cx=A(Bx)\quad\text{for all }x}
$$

这个要求为什么就把答案定死了？

试着把输入换成标准基向量 $e_j$。它只有第 $j$ 个位置是 1，其余全是 0。矩阵乘上它，就恰好取出了自己的第 $j$ 列。

$$
Ce_j=A(Be_j)
$$

左边是 $C$ 的第 $j$ 列。右边先取出 $B$ 的第 $j$ 列，再对这一列做一次变换 $A$。每一列都这样确定了，整个矩阵自然也就唯一确定了。

回到最开始的例子，令 $x=1,y=0$。中间得到 $(2,4)$，最后得到 $(40,52)$。这正是结果的第一列。

---

以前学线代，我先记住了一个觉得很诡异的计算规则，后来才知道它可以用来表示线性变换的复合。今天倒过来想了一遍。

**线性关系 → 连做两次变换 → 代入消元 → 合并同类项 → 矩阵乘法。**

原来当我在草稿纸上找 $p$ 里 $x$ 的系数时，我就已经在拿左边的第一行乘右边的第一列了。

[← Day 1](./day-01.md) · [Back to the notebook](./README.md)
