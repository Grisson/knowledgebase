Or [[Multi-Armed Bandit]] Or [[K-armed Bandit]] problem

[[Exploration]]

[[Evaluative Feedback]] vs. [[Instructive Feedback]]

[[nonassociative]] setting

[[K-armed Bandit]]: Repeatedly choose among k different options(actions). After each choice, a numerical reward is chosen from a stationary probability distribution. The main objective is to maximize the expected total reward over some time period.


In the [[bandit problems]], each of the *k* actions has an expected or mean reward given when the action is selected.

The __value__ of an arbitrary action *a*, denoted as  $$ q_{*}(a)=\mathbb{E}[R_{t}|A_{t}=a] $$

The *action* with greatest estimation is called __greedy__ action. When you select one of these actions, we say that you are *exploiting* your current knowledge of the values of the actions. If instead you select one of the nongreedy actions, then we say you are *exploring*, because this enables you to improve your estimate of the nongreedy action’s value.

[[action-value method]]
[[greety action selection]]

## Incremental Implementation
$$ Q_{n} = \frac {R_{1}+R_{2}+\dots+R_{n-1}}{n-1} $$
$R_{i}$ denote the reward received after the $i$th selection of this action. 
$Q_{n}$ denote the estimation of the value after it has been selected $n-1$ times. 

$$ 
\begin{aligned}
Q_{n+1} &= \frac{1}{n}\sum_{i=1}^{n}R_{i}  \\
&= Q_{n} + \frac{1}{n}[R_{n} - Q_{n}] 
\end{aligned}
$$

General Form: $$ NewEstimate = OldEstimate + StepSize*[Target - OldEstimate] $$
The expression $[Target-OldEstimate]$  is an error in the estimate. 