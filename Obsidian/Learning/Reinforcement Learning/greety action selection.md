Greedy action selection always exploits current knowledge to maximize immediate reward
$$ 
\begin{flalign*}
A_{t} =  \operatorname*{arg\,max}_{x} Q_{t}(a) 
\end{flalign*}
$$
A simple alternative is to behave greedily most of the time, but every once in a while, say with small probability $\varepsilon$ , selects  randomly from among all the actions with equal probability, independently of the action-value estimates. *$\varepsilon$-greedy methods*