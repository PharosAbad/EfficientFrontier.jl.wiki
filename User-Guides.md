[EfficientFrontier.jl](https://github.com/PharosAbad/EfficientFrontier.jl) compute the Entire Efficient Frontier by Status-Segment Method. The Status-Segment Method is a two-stage method:

1. find out the status of each asset, that is, whether the weight of the asset falls on the upper or lower bounds of the interval (`OUT`: `DN` or `UP`), or in the middle of the interval (`IN`). We use simplex method to identify the status
1. find out the efficient segment of the CL (critical line), that is, the value range of the slope in the EV plane.

To find the entire efficient frontier, we first define a portfolio selection model, referred to as frontier model (`FP`) in this guide.

**Remark**: The relationship between [`FP(L)` and `FP(mu)`](https://github.com/PharosAbad/EfficientFrontier.jl/wiki#fpl-and-fpmu)

$$
\mathrm{FP}(\mathrm{mu}=\mu)=\mathrm{FP}(\mathrm{L}=a_{2}(\mu-\mu_{o}))
$$

and

$$
\mathrm{FP}(\mathrm{L}=L)=\mathrm{FP}(\mathrm{mu}=\frac{L}{a_{2}}+\mu_{o})
$$


# Define an `FP` model

[A Quick Example](https://github.com/PharosAbad/EfficientFrontier.jl/wiki/A-Quick-Example)

The simplest FP model is no-short-sale model, defined by

```Julia
P = Problem(E, V)
```

which computes $\mathrm{FP}_0$

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& \mathbf{z}\geq 0\in\mathbb{R}^{N}
\end{array}
$$

## Downside and Upside Bounds
To add upper bounds

```Julia
P = Problem(E, V, u)
```
defines the following $\mathrm{FP}_1$ model

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& 0\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

If the lower bounds is not zero


```Julia
P = Problem(E, V, u, d)
```
defines $\mathrm{FP}_2$

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& \boldsymbol{d}\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

**Remark**: An upside bound of $\infty$ means no upper bound
* we reset any $d=\infty$ or $d=-\infty$ downside bounds to $d=-1$
* we reset the elements where $u < d$  to $u = d$, to make sure $\boldsymbol{u}\geq\boldsymbol{d}$ 
* we reset the elements where $u < 0$  to $u = 0$, to make sure $\boldsymbol{u}\geq 0$ 

## Inequalities Constraints
We now add inequalities constraints

```Julia
P = Problem(E, V, u, d, G, g)
```
defines $\mathrm{FP}_4$

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{z}^{\prime}\mathbf{1}=1\\
& \mathbf{Gz}\leq\mathbf{g}\in\mathbb{R}^{J}\\
& \boldsymbol{d}\leq\mathbf{z}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

Do NOT convert $\mathbf{Gz}\leq\mathbf{g}$ to equalities $\mathbf{Gz} +\mathbf{y} =\mathbf{g}$ by adding slack variables $\mathbf{y}\geq 0$. That may break our procedure.
## Equality Constrains

And finally, add equality constrains if needed


```Julia
P = Problem(E, V, u, d, G, g, A, b)
```
defines the full `FP` model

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

## General `FP` model

To define a general `FP` model

```Julia
Problem(E::T, V; u, d, G, g, A, b, equilibrate) where T
```

the default values are

```Julia
Problem(E, V;
    u=fill(Inf, length(E)),
    d=zeros(length(E)),
    G=ones(0, length(E)),
    g=ones(0),
    A=ones(1, length(E)),
    b=ones(1),
    equilibrate=false)
```

which defines the $\mathrm{FP}_0$ model, a no short-sale model. `equilibrate=true` will scale the data to improve precision. Note the `E::T`, which means that the type of `E` will determine the type of `Problem`. For example, if `E` is a `Vector{BigFloat}`, all other arguments will be converted to corresponding types of `BigFloat`.

Using keyword arguments, we can define any `FP` model. For example, to define an `FP` model without inequality constraints 

```Julia
Problem(E, V; A=A, b=b)
```

the unspecified terms,  `u`, `d`, `G` and `g` will take default values. Hence, we have defined

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}-L\mathbf{z}^{\prime}\boldsymbol{\mu}\\
s.t. & \mathbf{Az}=\mathbf{b}\in\mathbb{R}^{M}\\
& \mathbf{z}\geq 0\in\mathbb{R}^{N}
\end{array}
$$

# Compute Efficient Frontier

We first find out the Critical Lines, then compute all corner portfolios

## Critical Lines

`EfficientFrontier.ECL`  compute the Entire Efficient Frontier by Status-Segment Method

```Julia
aCL = EfficientFrontier.ECL(P)
```
The output `aCL` is a vector of the following structure

```Julia
struct sCL{T<:AbstractFloat}    #critical line segment
    S::Vector{Status}   # (N+J)x1
    K::Integer  #number of IN assets
    L1::T #higher lambda
    I1::Vector{Event{T}}   #go in/out events at L1
    L0::T #lower lambda
    I0::Vector{Event{T}}   #go in/out events at L0
    alpha::Vector{T}  # K x 1
    beta::Vector{T}   # K x 1
end
```

`EfficientFrontier.ECL`  allows user supplied `init::Function` to identify the status of the initial critical line

```Julia
aCL = ECL(PS::Problem; init::Function=SimplexCL!; numSettings = Settings(PS), settings=SettingsQP(PS), settingsLP=SettingsLP(PS))
```
go see [`initClarabel.jl`](https://github.com/PharosAbad/EfficientFrontier.jl/blob/main/examples/initClarabel.jl) for more information.

## Corner Portfolios

Given the Critical Lines, `eFrontier` compute the Efficient Frontier by reordering the Corner Portfolios

```Julia
aEF = eFrontier(aCL, P)
```

Corner portfolios are stored in a vector of the following structure

```Julia
struct sEF    #Efficient Frontier       Float64 is OK
      Ap::Matrix{Float64}     # v=a₂μ²+a₁μ+a₀, each row [a₂ a₁ a₀]
      mu::Vector{Float64}     #higher mean
      sgm::Vector{Float64}    #higher sigma
      Z::Matrix{Float64}      #weights, each corner portfolio in one row
      ic::Vector{Int64}       #id of related critical line
end
```


Corner portfolios are the endpoints of parabola segments of efficient frontier in the mean-variance plane. Equivalently, corner portfolios are the endpoints of efficient segment of critical lines and the LVEP (Lowest Variance Efficient Portfolio). The LVEP, also called GMVP (Global Minimum Variance Portfolio) may not be an endpoint of efficient segment of critical lines.



# Efficient Portfolios

The goal of portfolio optimization is to find an efficient portfolio to invest. Given corner portfolios `aEF`, and chose your desired expected portfolio return `mu`

```Julia
 z = ePortfolio(aEF, mu)     #weight of the efficient portfolio given mu
```
gives you the portfolio weights.

The above steps can do in one-step (`P -> z`, not `P -> Critical Lines -> Corner Portfolios -> z`)
```Julia
 z = ePortfolio(P, mu)     #weight of the efficient portfolio given mu
```

# As a QP Solver

If your quadratic programming model happens to be our `FP` model in any form, you can solve your QP by our [EfficientFrontier.jl](https://github.com/PharosAbad/EfficientFrontier.jl). 

```Julia
 z = ePortfolio(P; L=L0)     #weight of the efficient portfolio given L=L0>=0
#or
z = ePortfolio(P, mu)
```

We will provide you the fastest speed, and the best accuracy. Cause we are the first analytical solver ever (maybe, the only one in town), we do not suffer [problems of one kind or another](https://github.com/PharosAbad/LightenQP.jl/wiki/Speed-and-Accuracy#summary) as numerical solvers do.


