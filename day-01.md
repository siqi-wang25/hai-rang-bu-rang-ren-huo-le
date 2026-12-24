[← Back to the notebook](./README.md)

# Day 1 — From Linear Combinations to the AM–GM Inequality

*Siqi Wang · December 24–25, 2026 · Gilbert Strang, Introduction to Linear Algebra, §§1.1–1.2*

## 1. Keywords

| Concept | Key idea |
| --- | --- |
| Scalar | A numerical value |
| Vector | An element of a vector space |
| Component | An individual entry of a coordinate vector |
| Vector Addition | Combining vectors component-wise |
| Scalar Multiplication | Scaling a vector by a scalar |
| Linear Combination | A weighted sum of vectors |
| Span | The set of all possible linear combinations |
| Linear Independence | No vector can be expressed as a linear combination of the others |
| Dimension | The number of vectors in a basis |
| Norm | A measure of vector length |
| Unit Vector | A vector of length one |
| Dot Product | An operation connecting algebra and geometry |
| Orthogonality | A zero dot product |
| Cosine Similarity | The normalized dot product |
| Cauchy–Schwarz Inequality | A bound on the magnitude of a dot product |
| Triangle Inequality | A bound on the length of a vector sum |
| Arithmetic Mean | An average based on addition |
| Geometric Mean | An average based on multiplication |

## 2. Vectors, Points, and Coordinates

A vector in $`\mathbb R^n`$ can be represented as

```math
\mathbf{v}= \begin{bmatrix} v_1\\
 v_2\\
 \vdots\\
 v_n \end{bmatrix}.
```

The notation $`(v_1,v_2,\ldots,v_n)`$ is also commonly used.

This raises a seemingly trivial question. If a vector and a point share the same coordinates, what distinguishes them?

A point describes a position. A geometric vector describes a displacement.

For example, given

```math
A=(1,1),\qquad B=(4,3),
```

we obtain

```math
\overrightarrow{AB} = \begin{bmatrix}4-1\\
3-1\end{bmatrix} = \begin{bmatrix}3\\
2\end{bmatrix}.
```

The same displacement can originate from infinitely many different points.

Once an origin $`O`$ is chosen, every point $`P`$ corresponds uniquely to a position vector.

```math
P\longleftrightarrow\overrightarrow{OP}.
```

This explains why points and vectors can share the same numerical representation.

## 3. Linear Combinations

Two fundamental operations are sufficient to construct any finite linear combination.

**Vector addition**

```math
\mathbf{v}+\mathbf{w} = \begin{bmatrix} v_1+w_1\\
 v_2+w_2 \end{bmatrix}.
```

**Scalar multiplication**

```math
c\mathbf{v}= \begin{bmatrix} cv_1\\
cv_2 \end{bmatrix}.
```

Combining these operations gives a linear combination.

```math
\boxed{ \mathbf{x}=\sum_{i=1}^{n}c_i\mathbf{v}_i }
```

The coefficients can be arbitrary real numbers.

For example,

```math
\mathbf{v}=(1,2),\qquad \mathbf{w}=(3,1).
```

Then

```math
\begin{aligned}
2\mathbf{v}+3\mathbf{w} &=2(1,2)+3(3,1)\\
 &=(2,4)+(9,3)\\
 &=(11,7).
\end{aligned}
```

Vector addition itself is a special case of a linear combination in which every coefficient equals one.

### A connection to matrix multiplication

Suppose a matrix is constructed by arranging vectors as columns.

```math
A= \begin{bmatrix} \mathbf{a}_1&\mathbf{a}_2&\cdots&\mathbf{a}_n \end{bmatrix}.
```

Then

```math
\boxed{ A\mathbf{x}=\sum_{i=1}^{n}x_i\mathbf{a}_i }
```

For example,

```math
\begin{bmatrix} 1&3\\
 2&1 \end{bmatrix} \begin{bmatrix} 2\\
3 \end{bmatrix} = 2\begin{bmatrix}1\\
2\end{bmatrix} + 3\begin{bmatrix}3\\
1\end{bmatrix}.
```

**Matrix-vector multiplication constructs a linear combination of the columns of a matrix.**

This is already a useful way to interpret the operation $`W\mathbf x`$ in a neural network.

## 4. From One Linear Combination to All Linear Combinations

What happens when we allow the coefficients to vary over all real numbers?

We obtain the **span**.

```math
\operatorname{span}(\mathbf{v}_1,\ldots,\mathbf{v}_n) = \left\lbrace  \sum_{i=1}^{n}c_i\mathbf{v}_i \mid c_i\in\mathbb{R} \right\rbrace.
```

Consider three vectors in $`\mathbb R^3`$.

```math
\mathbf{u}=(1,0,0), \quad \mathbf{v}=(0,1,0), \quad \mathbf{w}=(0,0,1).
```

| Linear combinations | Resulting set | Dimension |
| --- | --- | --- |
| $`c\mathbf u`$ | A line | 1   |
| $`c\mathbf u+d\mathbf v`$ | A plane | 2   |
| $`c\mathbf u+d\mathbf v+e\mathbf w`$ | $`\mathbb R^3`$ | 3   |

However, adding another vector does not necessarily increase the dimension.

Suppose instead that

```math
\mathbf{w}=(1,1,0)=\mathbf{u}+\mathbf{v}.
```

Then

```math
\begin{aligned}
c\mathbf{u}+d\mathbf{v}+e\mathbf{w} &=c\mathbf{u}+d\mathbf{v}+e(\mathbf{u}+\mathbf{v})\\
 &=(c+e)\mathbf{u}+(d+e)\mathbf{v}.
\end{aligned}
```

The third vector introduces no additional independent direction.

Consequently,

```math
\operatorname{span}(\mathbf{u},\mathbf{v},\mathbf{w}) = \operatorname{span}(\mathbf{u},\mathbf{v}).
```

This motivates the concepts of linear independence, basis, dimension, and rank.

## 5. Vector Length and Normalization

The Euclidean norm of a vector is

```math
\boxed{ \lVert \mathbf{v} \rVert _2= \sqrt{\sum_{i=1}^{n}v_i^2} }
```

For example,

```math
\mathbf{v}=(3,4)
```

has length

```math
\lVert \mathbf{v} \rVert =\sqrt{3^2+4^2}=5.
```

A nonzero vector can be normalized by dividing it by its length.

```math
\hat{\mathbf{v}} =\frac{\mathbf{v}}{\lVert \mathbf{v} \rVert }.
```

Therefore,

```math
\hat{\mathbf{v}} =\left(\frac{3}{5},\frac{4}{5}\right).
```

It is easy to verify that

```math
\lVert \hat{\mathbf{v}} \rVert =1.
```

Every nonzero vector can thus be decomposed into its magnitude and unit direction.

```math
\boxed{ \mathbf{v}=\lVert \mathbf{v} \rVert \hat{\mathbf{v}} }
```

## 6. Why Does the Dot Product Capture an Angle?

The algebraic definition of the dot product is surprisingly simple.

```math
\mathbf{v}\cdot\mathbf{w} =\sum_{i=1}^{n}v_iw_i.
```

Its geometric interpretation is considerably more interesting.

```math
\boxed{ \mathbf{v}\cdot\mathbf{w} =\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert \cos\theta }
```

Why should multiplying corresponding components and adding them together reveal anything about an angle?

### A short proof in two dimensions

Let $`\theta`$ be the angle between two unit vectors with direction angles $`\alpha`$ and $`\beta`$.

```math
\mathbf{u}=(\cos\alpha,\sin\alpha),\qquad \mathbf{v}=(\cos\beta,\sin\beta).
```

Their dot product is

```math
\begin{aligned}
\mathbf{u}\cdot\mathbf{v} &=\cos\alpha\cos\beta+\sin\alpha\sin\beta\\
 &=\cos(\beta-\alpha)\\
 &=\cos\theta.
\end{aligned}
```

The second equality follows from the cosine difference identity.

For arbitrary nonzero vectors, we can separate their magnitudes from their directions.

```math
\begin{aligned}
\mathbf{v}\cdot\mathbf{w} &=(\lVert \mathbf{v} \rVert \hat{\mathbf{v}}) \cdot(\lVert \mathbf{w} \rVert \hat{\mathbf{w}})\\
 &=\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert  (\hat{\mathbf{v}}\cdot\hat{\mathbf{w}})\\
 &=\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert \cos\theta.
\end{aligned}
```

An immediate consequence is rotational invariance. Rotating both vectors by the same angle preserves their dot product.

## 7. Cosine Similarity

Rearranging the previous equation gives

```math
\boxed{ \cos\theta= \frac{\mathbf{v}^\top\mathbf{w}} {\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert } }
```

| Angle | Cosine similarity | Interpretation |
| --- | --- | --- |
| $`0^\circ`$ | 1   | Same direction |
| $`60^\circ`$ | 0.5 | Acute angle |
| $`90^\circ`$ | 0   | Orthogonal |
| $`120^\circ`$ | −0.5 | Obtuse angle |
| $`180^\circ`$ | −1  | Opposite directions |

For example, let

```math
\mathbf{v}=(2,1),\qquad\mathbf{w}=(1,2).
```

Then

```math
\mathbf{v}\cdot\mathbf{w}=4
```

and

```math
\lVert \mathbf{v} \rVert =\lVert \mathbf{w} \rVert =\sqrt5.
```

Therefore,

```math
\cos\theta=\frac{4}{5}=0.8.
```

This explains a familiar operation in embedding retrieval.

```python
import torch.nn.functional as F

# Each row of v and w is a nonzero embedding.
v = F.normalize(v, dim=-1)
w = F.normalize(w, dim=-1)
similarity = v @ w.T
```

Once embeddings have unit length, their dot products directly measure cosine similarity.

## 8. Three Inequalities Connected by the Dot Product

This was my favorite discovery of the day.

### 8.1. Cauchy–Schwarz Inequality

```math
\boxed{ |\mathbf{v}\cdot\mathbf{w}| \leq\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert  }
```

Equivalently,

```math
\left|\sum_{i=1}^{n}v_iw_i\right| \leq \sqrt{\sum_{i=1}^{n}v_i^2} \sqrt{\sum_{i=1}^{n}w_i^2}.
```

The single bars give the absolute value of the dot product, a scalar. The double bars give each vector’s length. For nonzero vectors, the geometric argument uses

```math
|\cos\theta|\leq1.
```

We can also prove it algebraically without introducing angles.

**Proof.** For any two unit vectors $`\mathbf u,\mathbf v`$,

```math
\begin{aligned}
0&\leq\lVert \mathbf{u}-\mathbf{v} \rVert ^2\\
 &=2-2\mathbf{u}\cdot\mathbf{v}.
\end{aligned}
```

Therefore,

```math
\mathbf{u}\cdot\mathbf{v}\leq1.
```

Similarly,

```math
0\leq\lVert \mathbf{u}+\mathbf{v} \rVert ^2 =2+2\mathbf{u}\cdot\mathbf{v}.
```

Hence,

```math
-1\leq\mathbf{u}\cdot\mathbf{v}\leq1.
```

Normalizing arbitrary nonzero vectors gives the general result. The zero-vector case is immediate.

Equality holds exactly when the two vectors are linearly dependent.

### 8.2. Triangle Inequality

```math
\boxed{ \lVert \mathbf{v}+\mathbf{w} \rVert  \leq\lVert \mathbf{v} \rVert +\lVert \mathbf{w} \rVert  }
```

**Proof.** Applying Cauchy–Schwarz,

```math
\begin{aligned}
\lVert \mathbf{v}+\mathbf{w} \rVert ^2 &=(\mathbf{v}+\mathbf{w})\cdot(\mathbf{v}+\mathbf{w})\\
 &=\lVert \mathbf{v} \rVert ^2+2\mathbf{v}\cdot\mathbf{w}+\lVert \mathbf{w} \rVert ^2\\
 &\leq\lVert \mathbf{v} \rVert ^2+2\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert +\lVert \mathbf{w} \rVert ^2\\
 &=(\lVert \mathbf{v} \rVert +\lVert \mathbf{w} \rVert )^2.
\end{aligned}
```

Taking square roots completes the proof.

Equality holds when the nonzero vectors point in the same direction, or when either vector is zero.

### 8.3. Arithmetic Mean–Geometric Mean Inequality

For two nonnegative real numbers $`x,y`$,

```math
\boxed{ \sqrt{xy}\leq\frac{x+y}{2} }
```

I remember learning this inequality in high school. I had never thought about its relationship with vectors.

**Proof.** Construct two vectors by swapping their components.

```math
\mathbf{v}= \begin{bmatrix} \sqrt{x}\\
\sqrt{y} \end{bmatrix}, \qquad \mathbf{w}= \begin{bmatrix} \sqrt{y}\\
\sqrt{x} \end{bmatrix}.
```

Their dot product is

```math
\mathbf{v}\cdot\mathbf{w}=2\sqrt{xy}.
```

The product of their lengths is

```math
\lVert \mathbf{v} \rVert \lVert \mathbf{w} \rVert =x+y.
```

Applying Cauchy–Schwarz gives

```math
2\sqrt{xy}\leq x+y.
```

Dividing both sides by two completes the proof.

Equality holds exactly when $`x=y`$.

## 9. A Geometric Interpretation of the Gap Between Two Means

For the vectors $`(2,1)`$ and $`(1,2)`$ from Section 7, we have $`x=4`$ and $`y=1`$. The two means are $`2.5`$ and $`2`$. Their ratio $`2/2.5=0.8`$ is exactly the cosine similarity we calculated earlier. Is that a coincidence?

Let

```math
\mathrm{AM}=\frac{x+y}{2}, \qquad \mathrm{GM}=\sqrt{xy}.
```

Using the same two vectors, for $`x+y > 0`$, we obtain

```math
\cos\theta =\frac{2\sqrt{xy}}{x+y}.
```

Therefore,

```math
\boxed{\frac{\mathrm{GM}}{\mathrm{AM}}=\cos\theta}
```

The ratio between the geometric mean and the arithmetic mean is exactly the cosine similarity of these two vectors.

Suppose we fix the arithmetic mean at 5.

| $`x`$ | $`y`$ | AM  | GM  | Cosine similarity | Angle |
| --- | --- | --- | --- | --- | --- |
| 5   | 5   | 5   | 5.000 | 1.000 | 0°  |
| 6   | 4   | 5   | 4.899 | 0.980 | 11.54° |
| 7   | 3   | 5   | 4.583 | 0.917 | 23.58° |
| 8   | 2   | 5   | 4.000 | 0.800 | 36.87° |
| 9   | 1   | 5   | 3.000 | 0.600 | 53.13° |
| 10  | 0   | 5   | 0.000 | 0.000 | 90° |

As the two numbers become increasingly unequal, the angle between their associated vectors increases.

What about the difference between the two means?

```math
\begin{aligned}
\mathrm{AM}-\mathrm{GM} &=\frac{x+y}{2}-\sqrt{xy}\\
 &=\frac{(\sqrt{x}-\sqrt{y})^2}{2}\\
 &=\frac{1}{4}\lVert \mathbf{v}-\mathbf{w} \rVert ^2.
\end{aligned}
```

Thus,

```math
\boxed{ \mathrm{AM}-\mathrm{GM}=\frac{1}{4}\lVert \mathbf{v}-\mathbf{w} \rVert ^2 }
```

The gap between the two means is exactly one quarter of the squared Euclidean distance between the two constructed vectors.

Since squared distances are always nonnegative, the AM–GM inequality follows immediately.

Here is the picture I want to remember. Fix $`x+y`$ and draw the two arrows from the origin. They have the same fixed length and are mirror images across the line $`y=x`$. As the numbers approach equality, the arrowheads move closer together. When they meet, the gap between the means vanishes.

[← Back to the notebook](./README.md)
