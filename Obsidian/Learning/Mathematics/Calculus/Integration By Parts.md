## Prerequisite
* $(f(x)g(x))^{'}=f(x)g^{'}(x)+g(x)f^{'}(x)$
* $\int f(g(x))g^{'}(x)dx=\int f(g(x))dg(x)=\int f(u)du$

## Definitions
$\int f(x)g^{'}(x)dx=f(x)g(x)-\int g(x)f^{'}(x)dx$

In Leibnitz notation,
$\int udv=uv-\int vdu$

## Example
### Example #1
$\int x\cos(x)dx$
$=\int xd\sin(x)$
$=x\sin(x)-\int \sin(x)dx$
$=x\sin(x)-(-\cos(x))$
$=x\sin(x)+\cos(x)$
### Example #2
$\int x^{2}e^{-x}dx$
$=-\int x^2de^{-x}$
$=-(x^2e^{-x}-\int e^{-x}dx^2)$
$=-x^2e^{-x}+\int 2xe^{-x}dx$
$=-x^{2}e^{-x}+(-2)\int xde^{-x}$
$=-x^{2}e^{-x}-2\left( xe^{-x}-\int e^{-x}dx \right)$
$=-x^{2}e^{-x}-2\left( xe^{-x}+e^{-x}\right)$
$=-(x^{2}+2x+2)e^{-x}$
### Example #3
$\int e^{x}\sin(x)dx$
$=e^{x}\sin(x)-\int e^{x}d\sin(x)$
$=e^{x}\sin(x)-\int e^{x}\cos(x)dx$
$=e^{x}\sin(x)-(e^{x}\cos\left( x)-\int e^{x}d\cos(x) \right)$
$=e^{x}\sin(x)-e^{x}\cos(x)+\int e^{x}(-\sin(x))dx$
$\implies \int e^{x}\sin(x)dx=\frac{1}{2}(e^{x}\sin x-e^{x}\cos x)$
## Reference
[7.1-Integration-By-Parts.pdf](https://users.math.msu.edu/users/magyarp/Math133/7.1-Integration-By-Parts.pdf)
