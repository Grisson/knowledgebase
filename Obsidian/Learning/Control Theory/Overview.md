Passive/Active System

Active System
	- Open loop
	- Close loop

State Space System Of Ordinary Differential Equations

$\dot{X}=Ax$ is a linear systems of equations to describe how those states interacts with each other.
The solution of X is $x(t)=e^{At}x(0)$
- if A has any eigenvalues with a positive real part, the system will be unstable
- if all eigenvalues have negative real part, the system will be stable as time goes to infinity

But, in control theory, we focus on $\dot{X}=Ax+Bu$
* u is the control system
* B tells how the control system will effect the system

$y=Cx$ means measurement of linear combination of partial states

---
Assuming $x \in \mathbb{R}^{n}$ $R\;is\;n\times n\;matrix$, the solution of $\dot{X}=Ax$ is 
$x(t)=e^{At}x(0)$
The Taylor Serious of $e^{At} = I + At + \frac{A^{2}t^{2}}{2!} + \dots$  

