The action with greatest estimation is called ==🟡greedy action==. When you select one of these actions, we say that you are *exploiting* your current knowledge of the values of the actions. If instead you select one of the nongreedy actions, then we say you are *exploring*, because this enables you to improve your estimate of the nongreedy action’s value.

Greedy action selection always exploits current knowledge to maximize immediate reward
$$ 
\begin{flalign*}
A_{t} =  \operatorname*{arg\,max}_{x} Q_{t}(a) 
\end{flalign*}
$$
A simple alternative is to behave greedily most of the time, but every once in a while, say with small probability $\varepsilon$ , selects  randomly from among all the actions with equal probability, independently of the action-value estimates. *$\varepsilon$-greedy methods*