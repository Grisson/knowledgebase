The [[sample-average method]] can be written as following.
$$ 
\begin{aligned}
Q_{n+1} &= \frac {R_{1}+R_{2}+\dots+R_{n}}{n}  \\
&= \frac{1}{n}\sum_{i=1}^{n}R_{i}
\end{aligned}
$$
$R_{i}$ denote the reward received after the $i$th selection of this action. 
$Q_{n+1}$ denote the estimation of the value after it has been selected $n$ times. 

It can be further transformed. 

$$ 
\begin{aligned}
Q_{n+1} &= \frac{1}{n}\sum_{i=1}^{n}R_{i}  \\
 &= \frac{1}{n}\left( R_{n}+\sum_{i=1}^{n-1}R_{i}\right)\\
 &= \frac{1}{n} \left( R_{n} + (n-1)\frac{1}{n-1}\sum_{i=1}^{n-1}R_{i} \right) \\ \\
 &= \frac{1}{n}(R_{n}+(n-1)Q_{n}) \\
 &= \frac{1}{n}(R_{n}+nQ_{n}-Q_{n}) \\
 &= Q_{n} + \frac{1}{n}(R_{n} - Q_{n}) 
\end{aligned}
$$

==🟢The $R_{n}-Q_{n}$ is considered as error in the estimation.==

> [!important] Incremental update rule is an instance of a more general update rule

 General Form: $$ NewEstimate = OldEstimate + StepSize*[Target - OldEstimate] $$
 $$
 \begin{aligned}
  Q_{n+1} &= Q_{n}+a_{n}(R_{n}-Q_{n}) \\
 a_{n} &\in [0,1]
 \end{aligned}
$$

> [!Important] A consistent $SetpSize$ parameter can be used to solve a non-stationary bandit problem.

### Decaying past rewords
![[Decayed Pass Rewards]]
