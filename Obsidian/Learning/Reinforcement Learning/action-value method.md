$$ Q_{t}(a)=\frac{\sum_{i=1}^{t-1} R_{i}* 1_{A_{i}=a}}{\sum_{i=1}^{t-1} 1_{A_{t}=a}} $$

$1_{A_{i}=a}$  denotes the random variable that is 1 if predicate is true and 0 if it is not.

* If the denominator is zero, then we define Qt(a) as some default value, such as 0.
* As the denominator goes to infinity, by the law of large numbers, $Q_{t}(a)$ converges to $q_{*}(a)$. We call this the [[sample-average method]] for estimating action values

> [!note] [[sample-average method]] is one way to estimate the value function
![[sample-average method]]