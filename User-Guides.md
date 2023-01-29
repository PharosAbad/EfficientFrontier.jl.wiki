[EfficientFrontier.jl](https://github.com/PharosAbad/EfficientFrontier.jl) compute the Entire Efficient Frontier by Status-Segment Method. The Status-Segment Method is a two-stage method:

1. find out the status of each asset, that is, whether the weight of the asset falls on the upper or lower bounds of the interval (`OUT`: `DN` or `UP`), or in the middle of the interval (`IN`). We use simplex method to identify the status
1. find out the efficient segment of the CL (critical line), that is, the value range of the slope in the EV plane.

To find the entire efficient frontier, we first define a portfolio selection model, referred to as frontier model (`FP`) in this guide.

# Define an FP model

[A Quick Example](https://github.com/PharosAbad/EfficientFrontier.jl/wiki/A-Quick-Example)
The simplest FP model is no-short-sale model, defined by

```Julia
P = Problem(E, V)
```

which computes

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& \mathbf{z}\geq 0\in\mathbb{R}^{N}
\end{array}
$$

* To add upper bounds

```Julia
P = Problem(E, V, u)
```
defines the following `FP` model

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& 0\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

* If the lower bounds is not zero


```Julia
P = Problem(E, V, u, d)
```
defines

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& \boldsymbol{d}\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

* We now add inequalities constraints

```Julia
P = Problem(E, V, u, d, G, g)
```
defines

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& \mathbf{Gz}\leq\mathbf{g}\in\mathbb{R}^{J}\\
& \boldsymbol{d}\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

* And finally, add equality constrains if needed


```Julia
P = Problem(E, V, u, d, G, g, A, b)
```
defines

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{Az}=\mathbf{b}\in\mathbb{R}^{M}\\
& \mathbf{Gz}\leq\mathbf{g}\in\mathbb{R}^{J}\\
& \boldsymbol{d}\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

Noting that $\mathbf{Az}=\mathbf{b}$ does include $\mathbf{z}^{\prime}\mathbf{1}=1$ (and must be _the first equality constraint_), but NOT include $\mathbf{z}^{\prime}\boldsymbol{\mu}=\mu$. For $\mu=\mu_{o}+qL$ and $q\ge 0$, $\mu$ is determined by $L$.
