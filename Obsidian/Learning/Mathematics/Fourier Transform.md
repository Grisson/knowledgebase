## Overview
Fourier Transform is designed for non-periodic functions defined continuously from $-\infty$ to $\infty$.

## Definition
The Fourier Transform of a signal $f$ is 
$$
\begin{aligned}
F(\omega) &= \int_{-\infty}^{\infty}f(t)e^{(-i\omega t)}dt\\
&= \int_{-\infty}^{\infty}f(t)\cos(\omega t)dt-i\int_{-\infty}^{\infty}f(t)\sin(\omega t)dt
\end{aligned}
$$
$$j\omega\text{ lies on the imaginary axis}$$
The inverse Fourier Transform
$$
\begin{aligned}
\text{Given } F(\omega) &= \int_{-\infty}^{\infty}f(t)e^{j\omega t}dt \\
f(t) &= \frac{1}{2\pi}\int_{-\infty}^{\infty}F(\omega)e^{j\omega t}d\omega
\end{aligned}
$$

Just to compare with [[Laplace Transform]]
$$
\begin{aligned}
\mathcal{L}(f)=F(s) &= \int_{0}^{\infty}f(t)e^{st}dt
\end{aligned}
$$
$$\text{s can be any complex number in the region of convergence}$$


## References
[fourtran.dvi](https://web.stanford.edu/class/ee102/lectures/fourtran)
