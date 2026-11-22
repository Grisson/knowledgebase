
# Resources:
* [Multivariable Calculus | Mathematics | MIT OpenCourseWare](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/syllabus/)

# Vectors 

![[Vector.excalidraw|2000]]

## #Dot_Product 
* $\vec{A} \cdot \vec{B} = \sum a_{i}b_{i}$ 
* $\vec{A} \cdot \vec{B} = |A||B|\cos(\Theta)$
* $\vec{A} \cdot \vec{B} = 0\;\;if\text{ }\vec{A} \perp \vec{B}$
* $\vec{A}\cdot\vec{u}=\vec{A}\text{'s porjection on unit }\vec{u}$

## #Determinant
* #Laplace_Expansion
  $\det{B}=\sum_{i=1}^n(-1)^{i+j}b_{ij}C_{ij}$
  $M_{ij}$ is called __Minor__. It is determinant of the $(n-1)\times(n-1)$ matrix formed by deleting the $ith$ row and $jth$ column from B.
  $C_{ij}$ is called __cofactor__ of $b_{ij}$. It is basically minor multiplied by sign factor.
  $C_{ij}=(-1)^{(i+j)}M_{ij}$
* #Area of parallelogram
* #Area of triangle = $\frac{1}{2}$ #Area of parallelogram
* #Area of parallelepiped = det of three vectors

## #Cross_Product
* #Cross_Product is a vector
* #Cross_Product is defined with #Determinant 
  $A\times B= \left[\begin{matrix}i & j & k \\ a_{1} & a_{2} & a_{3} \\ b_{1} & b_{2} & b_{3}\end{matrix}\right]=i \left[\begin{matrix}a_{2} & a_{3} \\ b_{2} & B_{3}\end{matrix}\right] - j \left[\begin{matrix}a_{1} & a_{3} \\ b_{1} & b_{3}\end{matrix}\right] + k \left[\begin{matrix}a_{1} & a_{2} \\ b_{1} & b_{2}\end{matrix}\right] = \left[\begin{matrix}a_{2}b_{3}-a_{3}b_{2}, a_{3}b_{1}-a_{1}b_{3}, a_{1}b_{2}-a_{2}b_{1}\end{matrix}\right]$
* $\left\lvert{A\times B}\right\rvert=\text{Area of parallelogram with edge A and B}$
* Direction of $A \times B$ is $\perp$ to parallelogram with edge A and B
* Direction of $A \times B$ follows #right_hand_rule
* [[Lagrange Identity]] 
* $i \times j = k$ , $j \times k = i$, $k \times i = j$
* #anti-commutivity $A \times B = - B \times A$  e.g.  $j \times i=-k$
* #distributive_law $A \times \left( B + C\right) = A \times B + A \times C$
* #non-associativity $\left(A \times B \right)\times C \ne A \times \left(B \times C\right)$
* $i \times i = j \times j = 0$


# Matrix
1. Matrix Application
2. Meaning
	* $\begin{matrix}A\end{matrix}\begin{matrix}B\end{matrix}\vec{X}=A\left(\begin{matrix}B\end{matrix}\vec{X}\right)$ It represent do transformation B, then do transformation of A
	* $AB\neq BA$
	* Identity Matrix $\begin{matrix}I\end{matrix}$  s.t. $\begin{matrix}I\end{matrix}\begin{matrix}X\end{matrix}=\begin{matrix}X\end{matrix}$ , $\begin{matrix}I\end{matrix}\vec{x}=\vec{x}$
	  $\begin{matrix}I_{3}\end{matrix}=\left[ \begin{matrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{matrix}\right]$
	* Rotation Matrix
		* Rotation $90^{\circ}$ counterclockwise wise $\begin{matrix}R\end{matrix}=\left[\begin{matrix}0&-1\\1&0\end{matrix}\right]$
		 $\begin{matrix}R\end{matrix}\vec{i}=\left[\begin{matrix}0&-1\\1&0\end{matrix}\right]\left[\begin{matrix}1\\0\end{matrix}\right]=\left[\begin{matrix}0\\1\end{matrix}\right]$
3. Inverse of A $\begin{matrix}A^{-1}\end{matrix}$
	* $\begin{matrix}AA^{-1}\end{matrix}=\begin{matrix}A^{-1}A\end{matrix}=\begin{matrix}I\end{matrix}$
	* A must square
	* $AX=B \implies X=A^{-1}B$
	* $A^{-1}=\frac{1}{\det(A)}adj(A)$
	* Given $A=\left[\begin{matrix}2&3&3\\2&4&5\\1&1&2\end{matrix}\right]$, then -> [[Minors]] -> [[Cofactor]]->[[Transport]]-> $\frac{1}{\det(A)}$ -> $A^{-1}$
	* 


## Partial Derivatives 
$\frac{\partial f}{\partial x}(x_{0},y_{0})\partial = \lim_{ \Delta x \to 0 } \frac{f(x_{0}+\Delta x, y_{0})}{\Delta x}$
same for y 

The computation order of second order derivatives doesn't matter.

To solve $\frac{\Delta f}{\Delta x}(x_{0}, y_{0})$
1. first calculate the partial derivative $\frac{\Delta f}{\Delta x}$
2. use the $(x_{0}, y_{0})$ point in the partial derivative result from (1)


Approximation Formular: estimate how f will change if we change x and y at same time.
$\Delta z= f_{x}\Delta x+f_{y}\Delta y$

Given $z=f(x,y)$, the __linearization__ at point $({x_{0},y_{0}})$ follows form of the tangent approximation formular
$Z_{(x,y)}=Z|_{(x_{0},y_{0})}+Z_{x}|_{(x_{0}.y_{0})}(x-x_{0})+Z_{y}|_{(x_{0},y_{0})}(y-y_{0})$

Give $z=f(x,y)$, the __Tangent Plane__ at point $(a_{0},b_{0}, c_{0})$ is 
$(z-c_{0})=f_{x}|_{(a_{0},b_{0},c_{0})}(x-a_{0})+f_{y|_{(a_{0},b_{0},c_{0})}}(y-b_{0})$


## Optimization
The __Tangent Plane__ should be horizontal at local min/max point.










 