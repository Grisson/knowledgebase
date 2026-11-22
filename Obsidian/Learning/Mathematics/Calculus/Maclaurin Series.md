Maclaurin Series(a.k.a. 麦克劳林级数) is used to approximate complex functions as infinite sum of polynomial terms centered at $x=0$. 

The general formular of Maclaurin series of a function $f(x)$ is 

$$
f(x) = \sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}x^{n}=f(0)+f^{'}(0)x+\frac{f^{''}(0)}{2!}x^{2}+\frac{f^{'''}(0)}{3!}x^{3}+\dots
$$

* where $f^{n}(0)$ represents the n-th derivative of the function evaluated at $x=0$
* $n!$ represents the factorial of n.

## Common Maclaurin Series
### Exponential Function
$$
e^{x}=\sum_{n=0}^{\infty}\frac{x^{n}}{n!}=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\dots
$$
### Sine Function
$$
\sin(x)=\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n+1}}{(2n+1)!}=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\frac{x^7}{7!}+\dots
$$
### Cosine Function
$$
\cos(x)= \sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n}}{(2n)!}=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\frac{x^6}{6!}+\dots
$$
### Geometric Series (for $|x| \lt 1$)
$$
\frac{1}{1-x}=\sum_{n=0}^{\infty}x^{n}=1+x+x^{2}+x^{3}+\dots
$$
### Natural Logarithm:
$$
\ln(1+x)=\sum_{n=1}^{\infty}\frac{(-1)^{n-1}x^{n}}{n}=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}+\dots
$$

## Derive [[Euler's Formular]]