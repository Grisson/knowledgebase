## Definitions
It is designed for bounded internals(e.g. $[-\pi, \pi]$) or periodic functions. 
### Fourier Series for $f$
$\text{for a function } f: [-\pi,\pi]\to\mathbb{R}$
$$
f(x)=a+\sum_{n=1}^{\infty}b_{n}\cos(nx)+\sum_{n=1}^{\infty}c_{n}\sin(nx)
$$
### Fourier Coefficients for $f$
$\text{for a function }f:[-\pi,\pi]\to\mathbb{R}$
$$
a=\frac{1}{2\pi}\int_{-\pi}^{\pi}f(x)dx
$$
$$
b_{n}=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\cos(nx)dx
$$
$$
C_{n}=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\sin(nx)dx
$$
## Examples
### Example #1
Let $f:[-\pi,\pi]\to \mathbb{R}$ be the function $f(x)=x^2$, what is the Fourier Series for $f$?

Solution:
$a=\frac{1}{2\pi}\int_{-\pi}^{\pi}x^2dx=\frac{1}{2\pi}*\frac{x^3}{3}|_{-\pi}^{\pi}=\frac{1}{2\pi}*\frac{\pi^3-(-\pi)^3}{3}=\frac{\pi^2}{3}$
$b_{n}=\frac{1}{\pi}\int_{-\pi}^{\pi}x^2\cos(nx)dx$
$\;\;\;\;=\frac{1}{\pi}\int \frac{1}{n}x^{2}d\sin(nx)$
$\;\;\;\;=\frac{1}{\pi}\left(\frac{x^{2}\sin( nx)}{n}|_{-\pi}^{\pi} - \frac{1}{n}\int_{-\pi}^{\pi} \sin(nx)2xdx \right)$
$\because\int_{-\pi}^{\pi}\sin(nx)xdx$
$=\int \left( -\frac{1}{n} \right)xd\cos(nx)$ 
$=\left( -\frac{x}{n}\cos(nx)-\left( -\frac{1}{n} \right)\int \cos(nx)dx \right)$
$=(-\frac{x}{n}\cos(nx)|_{-\pi}^{\pi} - 0)$
$=2(-\frac{x}{n}\cos(nx)|_{0}^{\pi})$
$=2\left( -\frac{\pi \cos(n\pi)}{n} - \left( -\frac{0\cos(0)}{n} \right)\right)$
$=-\frac{2\pi \cos(n\pi)}{n}$
$=-\frac{2\pi(-1)^{n}}{n}$
$\therefore b_{n}=\frac{1}{\pi}\left( -\frac{2}{n}\left( -\frac{2\pi(-1)^{n}}{n} \right) \right) = \frac{4(-1)^{n}}{n^2}$
$c_{n}=\frac{1}{\pi}\int_{-\pi}^{\pi}x^{2}\sin(nx)dx=0$
$\because \sin(nx)\text{ is an odd funciton}$
$\therefore \text{its integal is 0}$

In summary, $f(x)=x^{2}=\frac{\pi^{2}}{3}+\sum_{n=1}^{\infty}(-1)^{n}\frac{4}{n^{2}}\cos(nx)$ 
## Derivation
### Proof #1: 
$\int_{-\pi}^{\pi}\sin(nx)dx=0\;\text{ for any integer } n\in\mathbb{Z}$

Solution: 
$\int_{-\pi}^{\pi} \sin(nx)dx = -\frac{\cos(nx)}{n}|_{-\pi}^{\pi}=(-\frac{\cos(n(\pi))}{n})-(-\frac{\cos(n(-\pi))}{n})=-\frac{\cos(n(\pi))}{n}+\frac{\cos(n(-\pi))}{n}$
$\because \cos(nx)=\cos(-nx)$
$\therefore \int_{-\pi}^{\pi} \sin(nx)dx=-\frac{\cos(n(\pi))}{n}+\frac{\cos(n(-\pi))}{n}=0$

---

### Proof #2: 
$\int_{-\pi}^{\pi}\cos(nx)dx=\begin{cases}  2\pi\text{    if }n=0 \\ 0\text{ otherwise}  \end{cases}$

Solution: 
$\text{if } n=0, \int_{-\pi}^{\pi}\cos(nx)dx=\int_{-\pi}^{\pi}\cos(0)dx=\int_{-\pi}^{\pi}1dx=x|_{-\pi}^{\pi}=2\pi$$\text{if }n\ne0, \int_{-\pi}^{\pi}\cos(nx)dx=\frac{\sin(nx)}{n}|_{-\pi}^{\pi}=\frac{\sin(n(\pi))}{n}-\frac{\sin(n(-\pi))}{n}$
$\because \sin(n\pi)=\sin(-n\pi)=0$
$\therefore \int_{-\pi}^{\pi}\cos(nx)dx=\frac{\sin(n(\pi))}{n}-\frac{\sin(n(-\pi))}{n}=0$

---
### Proof #3:
$\text{if }j,k\in\mathbb{N}\text{, }\int_{-\pi}^{\pi}\cos(jx)\cos(kx)dx=\begin{cases}\pi \text{ if }j=k\\0 \text{ otherwise}  \end{cases}$

Solution:
$\because 2\cos(\alpha)\cos(\beta)=\cos(\alpha-\beta)+\cos(\alpha+\beta)$
$\therefore \cos(jx)\cos(kx)=\frac{1}{2}\cos(jx-kx)+\cos(jx+kx)$

$\int_{-\pi}^{\pi}\cos(jx)\cos(kx)dx=\int_{-\pi}^{\pi} \frac{\cos(j-k)x+\cos(j+k)x}{2}dx$
$=\frac{1}{2}\int_{-\pi}^{\pi} \cos[(j-k)x]dx+\frac{1}{2}\int_{-\pi}^{\pi} \cos[(j+k)x]dx$

$\because j,k\in\mathbb{N}$
$\therefore (j+k)>0 \implies \frac{1}{2}\int_{-\pi}^{\pi}\cos[(j+k)x]dx=0$

$\text{if }j=k\text{, }\frac{1}{2}\int_{-\pi}^{\pi}\cos[(j-k)x]dx=2\pi$
$\text{if }j\ne k\text{, }\frac{1}{2}\int_{-\pi}^{\pi}\cos[(j-k)x]dx=0$

In summary, $\text{if }j,k\in\mathbb{N}\text{, }\int_{-\pi}^{\pi}\cos(jx)\cos(kx)dx=\begin{cases}\pi \text{ if }j=k\\0 \text{ otherwise}  \end{cases}$

For the same reason,  $\text{if }j,k\in\mathbb{N}\text{, }\int_{-\pi}^{\pi}\sin(jx)\sin(kx)dx=\begin{cases}\pi \text{ if }j=k\\0 \text{ otherwise}  \end{cases}$

Note: $2\sin{\alpha}\sin{\beta}=\cos{(\alpha-\beta)}-\cos{(\alpha+\beta)}$


## References
[[Fourier Transform]]
