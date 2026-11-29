$$
\begin{aligned}
Q_{n+1} &= Q_{n} + \alpha_{n}(R_{n}-Q_{n})  \\
&= \alpha R_{n} + Q_{n} - \alpha Q_{n} \\
&= \alpha R_{n} + (1-\alpha )Q_{n} \\
&= \alpha R_{n} + (1-\alpha )[\alpha R_{n-1} + (1 - \alpha )Q_{n-1}]  \\
&= \alpha R_{n} + (1-\alpha)\alpha R_{n-1} + (1- \alpha)^2Q_{n-1} \\ \\
&= \alpha R_{n} + (1-\alpha)\alpha R_{n-1} + (1-\alpha)^2\alpha R_{n-1} + \dots + (1-\alpha)^{n-1}\alpha R_{1} + (1-\alpha)^n Q_{1} \\
&= (1 - \alpha)^{n} Q_{1} + \sum_{i=1}^{n}\alpha(1 - \alpha)^{n-1}R_{i}
\end{aligned}
$$

- The contribution of $Q_{1}$ decreases exponentially with time.
- The reward further back in the time contribute exponentially less to the sum.
- Most recent data contributes more to the $Q$
