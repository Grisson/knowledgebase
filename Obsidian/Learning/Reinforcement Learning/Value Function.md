#Policy maps the current state onto a set of probabilities for taking each action.
$$\pi(s)=a$$
- ==🟡Deterministic Policy== map each state to a single action.  Multiple states can be mapped to same action. 
- ==🟡Stochastic Policy== assigns probabilities to each action in each state. 

> [!important] Policy can only depend on the current state.
> 
> It is not a valid policy if it selects action based on previous action. 

---
### state-value function
*State-value function* represents the expected return from ==🟡a given state under specific policy==.
$$v(s)\doteq E[G_{t}|S_{t}=s] \\
G_{t}=\sum_{k=0}^{\infty}\gamma^{k}R_{t+k+1}$$
### action-value function
*Action-value function* represents the expected return from ==🟡a give state after taking a specific action, later following a specific policy==.


==🟡Value Function== 
$$
v_{\pi}(s) \doteq E_{\pi}[G_{t}|S_{t}=s]
$$


$$
q_{\pi}(s,a) \doteq E_{\pi}[G_{t}|S_{t}=s, A_{t}=a]
$$

## Bellman Equation

