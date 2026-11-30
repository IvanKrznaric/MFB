# 10. Partial derivatives

## <span class = "h2-num">10.1 </span><span class = "h2-text"> Partial derivatives </span>
In this section, we are going to learn how to differentiate functions of several variables. The definition of such a derivative is analogous to the case of functions of one variable.

:::{tip} <span style = "color : #228B22"> Definition </span>
:icon: false
Let $f(x,y)$ be a function of two variables. If, for a fixed value of $x$, the limit 
\begin{equation*}
    \lim_{h \to 0} \frac{f(x,y+h)-f(x,y)}{h}
\end{equation*}
exists, then we say that the value of that limit is the **<span style = "color: green"> partial derivative </span>** of the function $f$ with respect to the variable $y$, and that limit is denoted by $f_y.$ <br>
In the same way, we define the partial derivative $f_x.$
:::

Before seeing how to *actually* compute partial derivatives of a function, we have to just briefly comment on a potential problem that could happen going forward. Throughout the whole previous chapter, we have spent a lot of time computing and using the derivative of a function of one variable, and we have gotten used to the rules and formulas we have used along the way in order to compute those derivatives. I think we can all agree that if would be quite inconvenient if now we needed to learn new rules and formulas in order to find partial derivatives of functions of several variables. Fortunately, this won't happen! As a consequence of the definition of a partial derivative of the function of several variables being analogous to the definition of a derivative of the function of one variable (notice the similarities between the two definitions!), all the same rules and formulas that we have previously learned in case of functions of one variable apply in the case of functions of several variables as well.

:::{note} Problem 10.1
:icon: false
Find the partial derivatives of the function $\displaystyle f(x,y) = 3x^2 + xy + \sqrt{y}.$
:::

:::{note} Problem 10.2
:icon: false
Find the partial derivatives of the function $\displaystyle f(x,y) = (x^2+y+4) \cdot e^y.$
:::

:::{note} Problem 10.3
:icon: false
Find the partial derivatives of the function $\displaystyle f(x,y) = \frac{2x-y}{x+y}.$
:::

:::{note} Problem 10.4
:icon: false
Find the partial derivatives of the function $\displaystyle f(x,y) = e^{-2x^2-4y^2+5x+3y}.$
:::

:::{note} Problem 10.5
:icon: false
Find the partial derivatives of the function $\displaystyle f(x,y,z) = e^{x \cdot z}-\ln(y \cdot z) +1.$
:::

## <span class = "h2-num">10.2 </span><span class = "h2-text"> Higher-order partial derivatives </span>
When dealing with functions of one variable, finding the second derivative of a function was easy - you simply take the derivative of the derivative. However, that approach no longer applies in case of functions of several variables because the phrase "derivative of the derivative" doesn't have any reasonable meaning: which derivative do we want to differentiate? With respect to which variable?

:::{figure} ./slike/parcijalne-derivacije-2-var.jpg
All the second-order partial derivatives of the function $f(x,y).$ In order to differentiate the function $f(x,y)$ twice, we need to specify which partial derivative are we differentiating and with respect to which variable. 
:::

:::{figure} ./slike/parcijalne-derivacije-3-var.jpg
All the second order partial derivatives of the function $f(x,y,z).$
:::

:::{note} Problem 10.6
:icon: false
Find all the second order partial derivatives of the function
\begin{equation*}
f(x,y) = 2x^3 -3xy +4y^4.
\end{equation*}
:::

:::{note} Problem 10.7
:icon: false
Let $\displaystyle f(x,y,z) = x \cdot e^{y+z^2}.$ Find the the third-order partial derivative $f_{xzz}.$
:::

## <span class = "h2-num">10.3 </span><span class = "h2-text"> Hessian matrix </span>

As we have seen in the previous section, if we are given a function $f$ of several variables then there is more than one second-order partial derivative. Because of that we can't speak of a single "second derivative" of such a function. However, we would like to have a one mathematical object that contains all of the second-order partial derivatives of the function $f$ and by looking back at the things we have learned in this course so far, we know one type of object that is very useful for keeping track of multiple data we care about - matrices. 

Therefore, we define the **<span style = "color: green"> Hessian matrix </span>** of the function $\displaystyle f(x_1, \dots, x_n)$ as
\begin{equation*}
H_f = \begin{bmatrix} f_{x_1, x_1} & \dots & f_{x_1, x_n} \\ \vdots & \dots & \vdots \\ f_{x_n, x_1} & \dots & f_{x_n, x_n} \end{bmatrix}.
\end{equation*}
For example, the Hessian matrix of a function $f(x,y)$ of two variables is given by
\begin{equation*}
H_f (x,y) = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}.
\end{equation*}

The following theorem is of big importance, since it tells us that the Hessian matrix is symmetric. 
:::{danger} <span style = "color: red"> Theorem (Schwartz-Young) </span>
:icon: false
Let $f(x_1, \dots, x_n)$ be a function of several variables. Then
\begin{equation*}
    f_{x_i, x_j} = f_{x_j, x_i}.
\end{equation*}
:::
In other words, the order in which you take higher-order partial derivatives does not matter. As a consequence, we won't need to explicitly compute all of the second-order partial derivatives of a function, since some of the are going to be mutually equal.

:::{note} Problem 10.8
:icon: false
Find the Hessian matrix of the function $\displaystyle f(x,y) = \ln\left(\frac{y}{x^2}\right).$
:::

