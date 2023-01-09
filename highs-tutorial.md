A brief highs tutorial
======================

Let's consider the problem posed in the [`highs` README file](https://github.com/lanl/highs/blob/master/README.md):

> What is the maximum total face value of three six-sided dice A, B, and C such that the difference in face value between A and B is exactly twice the difference in face value between B and C, where B is strictly greater than C?

Model formulation
-----------------

The first step is to express the problem in terms of the following basic structure:

```math
\begin{array}{ll}
  \text{Find vector}    & x \\
  \text{that minimizes} & c^T x + o \\
  \text{subject to}     & b_L \leq A x \leq b_H \\
  \text{and}            & d_L \leq x \leq d_L
\end{array}
```

As we're solving for the face values of A, B, C, $x$ should be defined as a vector of those three values:

```math
\begin{array}{ll}
  \text{Find vector}    & x
                          \quad \text{(where~} x \equiv \begin{bmatrix} A \\ B \\ C \end{bmatrix} \text{)}
\end{array}
```

The problem asks us to maximize rather than minimize, but this represents a trivial modification.  (Minimizing $f(x)$ is equivalent to maximizing $-f(x)$ although the software supports a minimization/maximization flag for convenience.)  What we're maximizing is the total face value of A, B, and C, which is to say A + B + C.  We simply express A + B + C as the vector inner product of [1 1 1] and [A B C]:

```math
\begin{array}{ll}
  \text{that maximizes} & \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}^T x + 0
\end{array}
```

This is called the *objective function*.

The next step is to express all of the constraints on A, B, and C in terms of the matrix inequality $b_L \leq A x \leq b_H$.  (Here, $A$ represents a matrix while A represents the first die's face value.)  Doing so typically requires a bit of algebraic manipulation but is rarely difficult.  Each constraint on A, B, and C will become a row of matrix $A$.

The first constraint that needs to be imposed is that the difference in face value between A and B is exactly twice the difference in face value between B and C.  As a mathematical expression that means A − B = 2(B − C).  This is how that expression can be converted to the required form:

    A − B = 2(B − C)
    A − B = 2B − 2C
    A − 3B + 2C = 0
    0 ≤ A − 3B + 2C ≤ 0
    0 ≤ [1 −3 2] ⋅ [A B C] ≤ 0

The second constraint that needs to be imposed is that B is strictly greater than C or, as a mathematical expression, B > C.  Reformulation proceeds as follows:

    B > C
    C < B
    0 < B − C
    1 ≤ B − C ≤ ∞
    0 ≤ [0 1 −1] ⋅ [A B C] ≤ ∞

Because only ≤ is supported, not <, we had to replace 0 < B − C with 1 ≤ B − C in the above.

The two *row constraints* (as they're called) can now be added to our model:

```math
\begin{array}{ll}
  \text{subject to}     & \begin{bmatrix} 0 \\ 1 \end{bmatrix}
                          \leq \begin{bmatrix} 1 & -3 & 2 \\ 0 & 1 & -1 \end{bmatrix} x
                          \leq \begin{bmatrix} 0 \\ \infty \end{bmatrix}
\end{array}
```

The problem implicitly specifies some *column constraints*.  (In this context, a "column" is one of the elements of $x$: A, B, or C.)  As A, B, and C are six-sided dice, each must take a value between 1 and 6.  This is easy to express in a model:

```math
\begin{array}{ll}
  \text{and}            & \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}
                          \leq x
                          \leq \begin{bmatrix} 6 \\ 6 \\ 6 \end{bmatrix}
\end{array}
```

Finally, the problem is in fact a *mixed-integer programming* (MIP) problem, also known as a *mixed-integer linear-programming* (MILP) problem, because some—in fact, in this case, all—variables being solved for (A, B, and C) are integers.  The model simply needs to be given that information:

```math
\begin{array}{ll}
  \text{with}           & x_0, x_1, x_2 \in \mathbb{Z}
\end{array}
```

Putting all of the above together yields the complete model for HiGHS to solve:

```math
\begin{array}{ll}
  \text{Find vector}    & x
                          \quad \text{(where~} x \equiv \begin{bmatrix} A \\ B \\ C \end{bmatrix} \text{)} \\
  \text{that maximizes} & \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}^T x + 0 \\
  \text{subject to}     & \begin{bmatrix} 0 \\ 1 \end{bmatrix}
                          \leq \begin{bmatrix} 1 & -3 & 2 \\ 0 & 1 & -1 \end{bmatrix} x
                          \leq \begin{bmatrix} 0 \\ \infty \end{bmatrix} \\
  \text{and}            & \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}
                          \leq x
                          \leq \begin{bmatrix} 6 \\ 6 \\ 6 \end{bmatrix} \\
  \text{with}           & x_0, x_1, x_2 \in \mathbb{Z}
\end{array}
```

Expression in Go
----------------

The `highs` package supports a reasonably direct translation of a model to Go code.  A model can be expressed by assigning values to the fields of a [`Model`](https://pkg.go.dev/github.com/lanl/highs#Model) `struct` or by invoking methods on an opaque [`RawModel`](https://pkg.go.dev/github.com/lanl/highs#RawModel) object.  The former tends to be easier to use while the latter provides additional functionality.  We will use `Model` for the current example.

### Objective function

```math
\begin{array}{ll}
  \text{Find vector}    & x
                          \quad \text{(where~} x \equiv \begin{bmatrix} A \\ B \\ C \end{bmatrix} \text{)} \\
  \text{that maximizes} & \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}^T x + 0
\end{array}
```

We start by declaring a `Model` variable:
```Go
var m highs.Model
```

As the default is to minimize the objective function, `m` must be set to maximize instead:
```Go
m.Maximize = true
```
We set the $c$ coefficients for the objective function in the `ColCosts` field:
```Go
m.ColCosts = []float64{1.0, 1.0, 1.0}
```
The constant offset, $o$, is zero.  As this is the default value we can omit the assignment to `m.Offset`.

### Row constraints

```math
\begin{array}{ll}
  \text{subject to}     & \begin{bmatrix} 0 \\ 1 \end{bmatrix}
                          \leq \begin{bmatrix} 1 & -3 & 2 \\ 0 & 1 & -1 \end{bmatrix} x
                          \leq \begin{bmatrix} 0 \\ \infty \end{bmatrix}
\end{array}
```

`highs` provides two mechanisms for defining the $A$ matrix and the $b_L$ and $b_H$ bounds.  Large problems are best specified in terms of `ConstMatrix` (for $A$), a list of nonzero elements; and `RowLower` (for $b_L$) and `RowUpper` (for $b_H$), each a dense list of values.  As our problem is small, we can use the [`AddDenseRow`](https://pkg.go.dev/github.com/lanl/highs#Model.AddDenseRow) convenience method to supply the two row constraints:
```Go
m.AddDenseRow(0.0, []float64{1.0, -3.0, 2.0}, 0.0)
m.AddDenseRow(1.0, []float64{0.0, 1.0, -1.0}, math.Inf(1))
```

### Column constraints

```math
\begin{array}{ll}
  \text{and}            & \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}
                          \leq x
                          \leq \begin{bmatrix} 6 \\ 6 \\ 6 \end{bmatrix}
\end{array}
```

Column constraints are provided via the `ColLower` and `ColUpper` fields:
```Go
m.ColLower = []float64{1.0, 1.0, 1.0}
m.ColUpper = []float64{6.0, 6.0, 6.0}
```

### Type constraints

```math
\begin{array}{ll}
  \text{with}           & x_0, x_1, x_2 \in \mathbb{Z}
\end{array}
```

The final line in the model indicates that A, B, and C should be integer-valued ([`IntegerType`](https://pkg.go.dev/github.com/lanl/highs#VariableType)) instead of real-valued ([`ContinuousType`](https://pkg.go.dev/github.com/lanl/highs#VariableType)):
```Go
m.VarTypes = []highs.VariableType{highs.IntegerType, highs.IntegerType, highs.IntegerType}
```

### Final steps

Once the model is constructed. `m.Solve` asks HiGHS to solve it.  The result is a [`Solution`](https://pkg.go.dev/github.com/lanl/highs#Solution) object.  The most important fields in a `Solution` are `Status`, which indicates if an optimal solution was found; `ColumnPrimal`, which represents the solution vector $x$; and `Objective`, which is the value of the objective function.

A [complete Go program](https://pkg.go.dev/github.com/lanl/highs#example-Model.Solve) corresponding to the above is presented in the [`highs` API documentation](https://pkg.go.dev/github.com/lanl/highs).
