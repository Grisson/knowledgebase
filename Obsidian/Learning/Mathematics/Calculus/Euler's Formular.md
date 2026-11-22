## Derivation
The [[Maclaurin Series]] for $e^{x}$ has following form.
$$
e^{x}=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\frac{x^4}{4!}+\dots
$$
Replacing $x$ with $ix$ ($i^2=-1$ )
$$
e^{ix} = 1+(ix)+\frac{(ix)^2}{2!}+\frac{(ix)^3}{3!}+\frac{(ix)^4}{4!}+\dots
$$
$$
\implies e^{ix}=1+(ix)+\frac{-x^2}{2!}+\frac{-iX^{3}}{3!}+\frac{x^4}{4!}+\dots
$$$$
\implies e^{ix}=1+ix-\frac{x^2}{2!}-i\frac{x^3}{3!}+\frac{x^4}{4!}+i\frac{x^5}{5!}-\dots\;\;\;\;\;\;(I)
$$
$\because$ the [[Maclaurin Series]] for $\sin x$ and $\cos x$ have following forms.
$$
\sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\dots
$$
$$
\cos x=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\dots
$$
$\therefore$  Grouping the terms in formula $\;(I)$
$$
e^{ix}=\left( 1-\frac{x^2}{2!}+\frac{x^4}{4!}-\dots\right)+\left( ix -i\frac{x^3}{3!}+i\frac{x^5}{5!}-\dots \right)
$$ 
$$
\implies e^{ix}=\cos(ix)+i\sin(x)
$$
