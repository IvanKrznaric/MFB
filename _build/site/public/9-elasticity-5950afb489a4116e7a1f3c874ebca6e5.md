# 9. Economic quantities and elasticity

## <span class = "h2-num">9.1 </span><span class = "h2-text"> Economic quantities</span>
In this section, we are going to use the following notation:
- **<span style = "color: green">quantity of production </span>** $\dots Q$
- **<span style = "color: green">price</span>** $\dots p$
- **<span style = "color: green">total cost function </span>** $\dots C(Q)$
- **<span style = "color: green">total revenue function </span>** $\dots R(Q)$
- **<span style = "color: green">profit function </span>** $\dots \Pi(Q) = R(Q) - C(Q)$
- **<span style = "color: green">marginal cost function </span>** $\dots MC(Q) = C'(Q)$
- **<span style = "color: green">marginal revenue function </span>** $\dots MR(Q) = R'(Q)$
- **<span style = "color: green">average cost function</span>** $\displaystyle \dots AC(Q) = \frac{C(Q)}{Q}$
- **<span style = "color: green">average revenue function </span>** $\displaystyle \dots AR(Q) = \frac{R(Q)}{Q}$
- **<span style = "color: green">demand function</span>** $\dots q(p)$

:::{note} Problem 9.1
:icon: false
Let the revenue and the total cost function be given by
\begin{equation*}
R(Q) = e^Q \cdot (5Q+5), \quad C(Q) = e^Q \cdot Q^2,
\end{equation*}
where $Q$ denotes the level of production.

Find the point of maximum profit and the corresponding maximal value.
:::

:::{note} Problem 9.2
:icon: false
The total cost function of some business model is given by
\begin{equation*}
C(Q) = \frac{Q^2}{100} + 25Q + 100,
\end{equation*}
where $Q$ denotes the level of production.

Find the point of minimum average cost and comupte the corresponding minimal value.
:::

In the next problem, we are going to see the role convexity plays when working with economic quantities. We covered the algorithm for finding the intervals over which a function is convex in the previous chapter, but the formal definition of the notion of convexity is the following.

:::{tip} <span style = "color : #228B22"> Definition </span>
:icon:false
The function $f : \langle a,b \rangle \rightarrow \mathbb{R}$ is **<span style = "color: green;"> convex </span>** if
\begin{equation*}
    f \left(\lambda \cdot x_1 + (1-\lambda) \cdot x_2 \right) \leq \lambda \cdot f(x_1) + (1-\lambda) \cdot f(x_2)
\end{equation*}
for all $x_1, x_2 \in \langle a,b \rangle$ and $\lambda \in [0,1]$.
:::

In the previous chapter, we have seen that we can check this property by using the second derivative: the function $f(x)$ is convex if $f''(x) \geq 0$.

:::{note} Problem 9.3
:icon: false
An investment fund is considering investing 10 million euros between two types of financial assets:
- Asset A, which offers high returns but is rather risky,
- Asset B, which offers lower returns but is considered to be safe.

A financial analyst at the fund is modelling the risk of such a portfolio by the function
\begin{equation*}
    R(x) = (x^2 + 1) \cdot e^{x-1}, \qquad 0 \leq x \leq 1
\end{equation*}
where $x$ denotes the percentage of 10 million euros that is being invested in asset A, while the remaining $1-x$ percent of the inital 10 million is going to be invested in asset B.

- Find the intervals over which the risk $R(x)$ of the investment is convex and concave.
-   After working on the possible solution, the analyst has proposed two possible strategies on how to invest those 10 million euros into these two assets:
    - Option 1. Invest 20% in asset A, and 80% in asset B.
    - Option 2. Invest 80% in asset A, and 20% in asset B.
    
    If the fund invests 50% of 10 million according to option 1 and the other 50% of 10 million according to option 2, compare the risk of such a combined investment with the average risk of original investments.
- Does the relationship from the previous part of the problem hold regardless of the percentages prescribed by individual options of investment? Explain your answer!
:::

## <span class = "h2-num">9.2 </span><span class = "h2-text"> Elasticity </span>

:::{tip} <span style = "color : #228B22"> Definition </span>
:icon: false
**<span style = "color:green">The coefficient of elasticity</span>** of the function $y(x)$ with respect to $x$ is given by 
\begin{equation*}
    E_{y,x} = \frac{x}{y} \cdot y'(x).
\end{equation*}
:::

When computed, the coefficient of elasticity has its interpretation: it tells us that if the independent variable $x$ increases by $1\%,$ then the value of $y$ will change by approximately $E_{y,x} \%$. So, if elasticity is positive, then $y$ will increase and if elasticity is negative, then $y$ will decrease.

Based on the value of the coefficient of elasticity, we have the following characterizations.

:::{tip} <span style = "color : #228B22"> Definition </span>
:icon: false
We say that a function $y(x)$ is
- **<span style = "color: green">inelastic</span>** with respect to $x$ if $\lvert E_{y,x} \rvert < 1.$
- **<span style = "color: green">elastic</span>** with respect to $x$ if $\lvert E_{y,x} \rvert > 1.$
- **<span style = "color: green">unit elastic</span>** with respect to $x$ if $\lvert E_{y,x} \rvert = 1.$
- **<span style = "color: green">perfectly inelastic</span>** with respect to $x$ if $E_{y,x} = 0.$
- **<span style = "color: green">perfectly elastic</span>** with respect to $x$ if $\lvert E_{y,x} \rvert = \infty.$
:::

:::{note} Problem 9.4
:icon: false
The demand function is given by
\begin{equation*}
    q(p) = \frac{100}{(p+2)^2},
\end{equation*}
where $p$ denotes the price.

Calculate the elasticity at the price-level $p = 2$ and interpret the result.
:::

:::{note} Problem 9.5
:icon: false
The demand function is given by
\begin{equation*}
    q(p) = \sqrt{120-4p},
\end{equation*}
where $p$ denotes the price.

Find the intervals over which the demand is elastic and inelastic.
:::

:::{note} Problem 9.6
:icon: false
:label: P96
Marija is working as an economist in a airline company and she's been given a task to model the demand for the flight tickets this airline provides. Based on the available data, Marija has chosen to model that demand by the function
\begin{equation*}
    q(p) = p \cdot e^{(n-5) \cdot p},
\end{equation*}
where $p$ denotes the average price, measured in hundreds of euros, of all the airline tickets sold by that company, while parameter $n$ denotes the number of daily flights, measured in thousands, that company provides.

If the average price of the tickets is equal to $p = 1$, determine the range of all possible values for the number of daily flights so that the demand is inelastic.
:::

````{solution} P96
:class: dropdown
If we want the function $q(p)$ to be inelastic at the level $p= 1$, then we need to compute the coefficient of elasticity, plug-in $p = 1$ and determine when the absolute value of the expression we got is less than $1$. 

First, let's compute the coefficient of elasticity:
\begin{equation*}
\begin{split}
E_{q,p} &= \frac{q}{p} \cdot q'(p) \\
&= \frac{q}{q \cdot e^{(n-5)p}} \cdot ( p \cdot e^{(n-5)p})' \\
&= \frac{1}{e^{(n-5)p}} \cdot (e^{(n-5)p} + p \cdot e^{(n-5)p} \cdot (n-5)) \\
&= \frac{1}{e^{(t+1)x}} \cdot e^{(n-5)p} \cdot (1+p(n-5)) \\
&= 1+p(n-5).
\end{split}
\end{equation*}
At the level $p = 1,$ we have $E_{1,p}(1) = n-4.$

Now, we want the absolute value of the coefficient of elasticity to be less than $1$, so:
\begin{equation*}
\begin{split}
\lvert & E_{q,p}(1) \rvert < 1 \\
\implies & \lvert n-4 \rvert < 1 \\
\implies & -1 < n-4 < 1 \quad /+4 \\
\implies & 3 < n < 5.
\end{split}
\end{equation*}
So, in order for the demand $q(p)$ to be inelastic at the level $p = 1$, the number of daily flights has to be between 3 and 5 units, that is between 3000 and 5000 flights.
`````
In this last series of problems in this chapter, we are going to be dealing with the relationship between elasticity and average/marginal quantities.

:::{note} Problem 9.7
:icon: false

Let $C(Q)$ be the total cost of production, where $Q$ denotes the amount of units produced.
- Determine the relationship between $E_{C,Q}$ and $E_{AC,Q}$,
- Determine the relationship between $E_{C,Q}$, $AC(Q)$ and $MC(Q)$.
:::

:::{note} Problem 9.8
:icon: false
The elasticity of the total cost function is given by
\begin{equation*}
    E_{C,Q} = \frac{Q}{\sqrt{Q+2}},
\end{equation*}
Find the level of production for which the average cost is equal to the marginal cost.
:::

:::{note} Problem 9.9
:icon: false
The elasticity of the average cost function is given by
\begin{equation*}
E_{AC,Q} = e^{2Q+7} - \sqrt{\ln(Q+500)},
\end{equation*}
Find the elasticity of the total cost function.
:::

