[← 回到《还让不让人活了😭》](./README.md)

# Day 1 · 从线性组合到均值不等式

2026.12.24–25 · Gilbert Strang, *Introduction to Linear Algebra*, §§1.1–1.2

今晚从一个很小的问题开始。数乘加上向量加法，就是线性组合吗？

读到后面，书里突然出现了高中熟悉的均值不等式。我最想弄明白的反倒成了另一件事。**几何平均数和算术平均数，怎么又和向量扯上关系了？**

## 关键词 · Keywords

| 概念 | 我想记住的直觉 |
| --- | --- |
| 分量 Component | 向量在选定的基下用哪些数表示？ |
| 数乘 Scalar Multiplication、向量加法 Vector Addition | 每一步走多远？几步合起来走了多远、朝哪个方向？ |
| 线性组合 Linear Combination、张成空间 Span | 选定系数能到哪儿？放开系数又能到哪些地方？ |
| 线性无关 Linear Independence、维数 Dimension | 最多能挑出几个彼此不可替代的向量？ |
| 范数 Norm、单位向量 Unit Vector | 向量有多长？怎么保留方向，把长度变成 1？ |
| 点积 Dot Product、正交 Orthogonality、余弦相似度 Cosine Similarity | 两个方向有多接近？怎样判断它们垂直？ |

## 1. 点和向量为什么可以写成同一对数？

在书里，向量既可以竖着写成列向量，也可以简写成有序数对。

$$
\mathbf v=\begin{bmatrix}3\\2\end{bmatrix}=(3,2).
$$

点 $P=(3,2)$ 说的是「我在哪儿」，向量 $\mathbf v$ 说的是「向右走 3，再向上走 2」。

从原点 $O$ 出发，走完刚好到 $P$。从 $A=(1,1)$ 出发，同样的走法却到了 $B=(4,3)$。

$$
\overrightarrow{AB}=(4-1,3-1)=(3,2)=\overrightarrow{OP}.
$$

选定原点以后，每个点都对应唯一的位置向量。教材里横着写的 $(3,2)$ 也可以只是列向量的简写，不能单凭小括号判断它是行向量。

## 2. 从一个线性组合到所有线性组合

取 $\mathbf v=(1,2)$，$\mathbf w=(3,1)$。先分别数乘，再逐分量相加。

$$
2\mathbf v+3\mathbf w=(2,4)+(9,3)=(11,7).
$$

这就是一次线性组合。向量加法 $\mathbf v+\mathbf w$ 是两个系数都取 1 的特例。把向量排成两列，还能认出熟悉的矩阵乘法。

$$
\begin{bmatrix}1&3\\2&1\end{bmatrix}
\begin{bmatrix}2\\3\end{bmatrix}
=2\begin{bmatrix}1\\2\end{bmatrix}
+3\begin{bmatrix}3\\1\end{bmatrix}
=\begin{bmatrix}11\\7\end{bmatrix}.
$$

**右边向量的每个分量，告诉我左边对应的那一列要取多少倍。**

把系数放开，允许它们各自取遍实数，包括零和负数。所有可能结果构成张成空间。

$$
\operatorname{span}(\mathbf v_1,\ldots,\mathbf v_n)
=\left\{\sum_{i=1}^n c_i\mathbf v_i \;\middle|\; c_i\in\mathbb R\right\}.
$$

在三维空间中，令 $\mathbf u=(1,0,0)$，$\mathbf v=(0,1,0)$。只用 $\mathbf u$ 能走遍一条直线，加上 $\mathbf v$ 就能走遍整个 $xy$ 平面。第三个向量呢？

- 如果 $\mathbf w=(0,0,1)$，三个坐标都能自由取值，张成整个三维空间。
- 如果 $\mathbf w=(1,1,0)$，它已经等于 $\mathbf u+\mathbf v$。无论怎么调系数，第三个坐标始终为零。

$$
c\mathbf u+d\mathbf v+e\mathbf w=(c+e)\mathbf u+(d+e)\mathbf v.
$$

第二种情况有三个系数，却只有两个独立方向。张成空间的维数，等于从这些向量里最多能挑出的线性无关向量个数。

## 3. 对应分量相乘再相加，怎么就算出了角度？

先把长度和方向分开。欧氏范数与单位向量分别为

$$
\|\mathbf v\|_2=\sqrt{\sum_i v_i^2},
\qquad
\hat{\mathbf v}=\frac{\mathbf v}{\|\mathbf v\|_2}
\quad(\mathbf v\ne\mathbf 0).
$$

例如 $(3,4)$ 的长度是 5，归一化后得到 $(3/5,4/5)$。下文省略范数的下标 2。

取两个二维单位向量，方向角分别为 $\alpha,\beta$。按点积定义计算，恰好得到高中学过的两角差公式。

$$
\begin{aligned}
\mathbf u\cdot\mathbf v
&=\cos\alpha\cos\beta+\sin\alpha\sin\beta\\
&=\cos(\beta-\alpha)=\cos\theta.
\end{aligned}
$$

同时转动两个向量，两个方向角增加相同的量，差值不变。点积也就不变。

把各自的长度乘回去，就得到点积的几何解释。这个等式对任意维欧氏空间中的两个非零向量都成立。

$$
\boxed{\sum_i v_iw_i=\mathbf v\cdot\mathbf w
=\|\mathbf v\|\|\mathbf w\|\cos\theta}
$$

两个非零向量点积为零时，它们正交。做 embedding 检索时，先把向量归一化再算点积，得到的正是余弦相似度。

## 4. 不用角度，能证明柯西不等式吗？

能。只需要用到长度的平方非负。对任意单位向量 $\mathbf u,\mathbf v$，

$$
\begin{aligned}
0&\leq\|\mathbf u-\mathbf v\|^2=2-2\mathbf u\cdot\mathbf v,\\
0&\leq\|\mathbf u+\mathbf v\|^2=2+2\mathbf u\cdot\mathbf v.
\end{aligned}
$$

第一行给出上界 1，第二行给出下界 $-1$。把任意两个非零向量归一化后代入，再乘回长度，就得到 **Cauchy–Schwarz Inequality**。有零向量时，两边都为零。

$$
\boxed{|\mathbf v\cdot\mathbf w|\leq\|\mathbf v\|\|\mathbf w\|}
$$

左边的单竖线取点积这个实数的绝对值，右边的双竖线取向量的长度。同向和反向都能取等号。

顺便还能证明**三角不等式（Triangle Inequality）**。

$$
\begin{aligned}
\|\mathbf v+\mathbf w\|^2
&=\|\mathbf v\|^2+2\mathbf v\cdot\mathbf w+\|\mathbf w\|^2\\
&\leq\|\mathbf v\|^2+2\|\mathbf v\|\|\mathbf w\|+\|\mathbf w\|^2\\
&=(\|\mathbf v\|+\|\mathbf w\|)^2.
\end{aligned}
$$

两边开方即得 $\|\mathbf v+\mathbf w\|\leq\|\mathbf v\|+\|\mathbf w\|$。这里两个非零向量只有同向才能取等号，因为反向时中间的点积是负数。

## 5. 交换两个分量，均值不等式就出现了

书里的例子取 $\mathbf v=(2,1)$ 和 $\mathbf w=(1,2)$。为什么特意交换分量？这样一来，**点积里出现两个相同的乘积，长度的平方里出现两个数的和**。

要让这两个量分别对应几何平均数和算术平均数，只需先对非负数 $x,y$ 开平方。

$$
\mathbf v=(\sqrt x,\sqrt y),\qquad
\mathbf w=(\sqrt y,\sqrt x).
$$

$$
\begin{aligned}
\mathbf v\cdot\mathbf w&=2\sqrt{xy}=2\,GM,\\
\|\mathbf v\|\|\mathbf w\|&=x+y=2\,AM.
\end{aligned}
$$

代入柯西不等式，再除以 2，就是二元均值不等式。

$$
\boxed{\underbrace{\sqrt{xy}}_{\text{Geometric Mean}}
\leq\underbrace{\frac{x+y}{2}}_{\text{Arithmetic Mean}}}
$$

回到书里的 $(2,1)$ 和 $(1,2)$，对应的是 $x=4,y=1$。点积是 4，长度之积是 5。于是几何平均数是 2，算术平均数是 2.5，余弦相似度是 0.8。

**等等，$2/2.5$ 不也正好是 $0.8$ 吗？**

## 6. 两个平均数的比值是余弦，差值呢？

对于上面这对特意构造的向量，只要 $x+y>0$，就有

$$
\boxed{\frac{GM}{AM}=\frac{2\sqrt{xy}}{x+y}=\cos\theta}.
$$

固定算术平均数为 5，看看两个数逐渐分开时发生了什么。

| x | y | AM | GM | 余弦相似度 | 夹角 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 5 | 5 | 5 | 5.000 | 1.000 | 0° |
| 6 | 4 | 5 | 4.899 | 0.980 | 11.54° |
| 7 | 3 | 5 | 4.583 | 0.917 | 23.58° |
| 8 | 2 | 5 | 4.000 | 0.800 | 36.87° |
| 9 | 1 | 5 | 3.000 | 0.600 | 53.13° |
| 10 | 0 | 5 | 0.000 | 0.000 | 90° |

再算差值。

$$
\begin{aligned}
AM-GM
&=\frac{x+y}{2}-\sqrt{xy}\\
&=\frac12(\sqrt x-\sqrt y)^2\\
&=\frac14\|\mathbf v-\mathbf w\|^2.
\end{aligned}
$$

最后一步里的四分之一从哪儿来？两个向量相减，得到的两个分量恰好互为相反数。平方再求和，同一个平方被算了两遍。

这也给出了均值不等式的另一个证明。距离的平方永远非负，只有两个端点重合时才为零，也就是 $x=y$。这个证明连 $x=y=0$ 都包括了，尽管这时夹角没有定义。

---

今晚本来只想复习向量加法。读到最后，发现高中做题时背过的「和一定，两个数相等时乘积最大」，居然可以画成两支长度固定、关于直线 $y=x$ 对称的箭头。它们越靠拢，点积越大。重合的那一刻，乘积也就最大了。

[返回目录](./README.md)
