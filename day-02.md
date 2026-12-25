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

Call the first transformation $B$, the second $A$, and their composition $C$. In matrix form, $AB=C$.

$$
\begin{bmatrix}
6 & 7 \\
8 & 9
\end{bmatrix}
\begin{bmatrix}
2 & 3 \\
4 & 5
\end{bmatrix}
=
\begin{bmatrix}
40 & 53 \\
52 & 69
\end{bmatrix}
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
