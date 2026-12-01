## Problem Definiton
Or [[Multi-Armed Bandit]] Or [[K-armed Bandit]] problem

[[K-armed Bandit]]: Repeatedly choose among ==k different options(actions)==. After each choice, a numerical =reward= is chosen from a <u>stationary probability distribution</u>. The main objective is to maximize the expected total reward over some time period.

In the [[Bandit Problem]], each of the *k* actions has an expected or mean reward given when the action is selected.

### Evaluative vs. Instructive

![[Evaluative Feedback]] 

![[Instructive Feedback]]

[[nonassociative]] setting

## Value of Action
The __value__ of an arbitrary action *a*, denoted as  $$ q_{*}(a) \doteq \mathbb{E}[R_{t}|A_{t}=a] $$

> [!tip] q(a) is unknown, so we estimate it!

## Action-Value method
![[action-value method]]

## Greedy Action Selection
![[greedy action selection]]

## Incremental Implementation
![[incremental implementation]]

Nonstationary Problem
Exponential Recency-Weighted Average


## Exploration-Exploitation Tradeoff
![[Exploration-Exploitation Tradeoff]]