The dynamics of an MDP $p(s^{'}, r| s, a)$ 

==🟡Markov Property== future state and reward only depends on the current state and action. 

==🟡Episodic Task==
Each episode ends in a terminal state. Episodes are independent
$$G_{t} \doteq R_{t+1} + R_{t+2} + R_{t+3} + \dots + R_{T} $$
==🟡Continuing Task==
No terminal status.
$$G_{t} \doteq R_{t+1} + R_{t+2} + R_{t+3} + \dots 
= \infty $$
Discount the rewards in the future by $\gamma$ where $0 \le \gamma < 1$
$$
\begin{aligned}
G_{t} &\doteq R_{t+1} + \gamma R_{t+2} + \gamma^{2}R_{t+3} + \dots + \gamma^{k-1}R_{t+k} + \dots \\
&= \sum_{k=0}^{\infty}\gamma^{k}R_{t+k+1}
\end{aligned}

$$
>[!note] Upbound
>$$ G_{t} = \sum_{k=0}^{\infty}\gamma^{k}R_{t+k+1} \le \sum_{k=0}^{\infty}\gamma^{k}R_{max} = R_{max}\sum_{k=0}^{\infty}\gamma^{k} = R_{max} \times \frac{1}{1-\gamma}$$

$$ G_{t}=R_{t+1} + \gamma G_{t+1} $$
