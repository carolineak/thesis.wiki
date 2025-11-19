When we perform the LU factorisation using the elimination algorithm, we end up with a dense matrix which will represent the down left corner of the LU factorised matrix. This means that our factorised matrix will be split up in four factors $A = L_s L_d U_d U_s$.   
Written as block matrices this looks like 
```math
\begin{align}
{\left[\begin{array}{ll}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{array}\right] } & =\left[\begin{array}{ll}
p L_{11} & \\
L_{21} & I
\end{array}\right]\left[\begin{array}{ll}
I & \\
& L_{22}
\end{array}\right]\left[\begin{array}{ll}
I & \\
& U_{22}
\end{array}\right]\left[\begin{array}{ll}
U_{11} & U_{12} \\
& I
\end{array}\right] \\
\end{align}
```
We multiply the matrices from the left
```math
\begin{align}
{\left[\begin{array}{ll}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{array}\right] } & =\left[\begin{array}{ll}
p L_{11} & \\
L_{21} & I
\end{array}\right]\left[\begin{array}{ll}
I & \\
& L_{22}
\end{array}\right]\left[\begin{array}{ll}
I & \\
& U_{22}
\end{array}\right]\left[\begin{array}{ll}
U_{11} & U_{12} \\
& I
\end{array}\right] \\
& =\left[\begin{array}{ll}
p L_{11} & \\
L_{21} & L_{22}
\end{array}\right]\left[\begin{array}{ll}
I & \\
& U_{22}
\end{array}\right]\left[\begin{array}{ll}
U_{11} & U_{12} \\
& I
\end{array}\right] \\
& =\left[\begin{array}{ll}
p L_{11} & \\
L_{21} & L_{22}
\end{array}\right]\left[\begin{array}{ll}
U_{11} & U_{12} \\
& I
\end{array}\right] \\
& =\left[\begin{array}{ll}
p L_{11} U_{11} & p L_{11} U_{12} \\
L_{21} U_{11} & L_{21} U_{12} + L_{22} U_{22}
\end{array}\right]
\end{align}
```
and end up with the expressions
```math
\begin{equation}
\begin{array}{lll}
A_{11}=p L_{11} U_{11} &  & \\
A_{12}=p L_{11} U_{12} & \Leftrightarrow & U_{12}=L_{11}^{-1} p^{T} A_{12} \\
A_{21}=L_{21} U_{11} & \Leftrightarrow &  L_{21}=A_{21} U_{11}^{-1} \\
A_{22}=L_{21} U_{12}+L_{22} U_{22} & \Leftrightarrow & L_{22} U_{22}=A_{22}-L_{21} U_{12}
\end{array}
\end{equation}
```
which can be seen are equivalent to the definitions of the block LU factorisation. 

This means that we can compute $b = Ax = L_s L_d U_d U_sx$.

### Why can we move the dense matrix to the bottom-left corner?
The previous holds, because $A_d$ is in the bottom-left corner and therefore we can just dense LU factorise it as the last step in the recursive algorithm.   
But in order to make is so, we permute the rows of the matrix A, such that the non-eliminated rows are before and above the eliminated rows.
(Insert example picture of A and B)   
Here B is the permuted version of A. B we can correctly LU factorise due to the eliminated rows being in the far right corner. 
```math
A = p_r p_r^T A p_c p_c^T
```
This holds because the permutation vectors are uniform. When permuting the rows and columns, we get the matrix on the form B that can be factorised.
```math
\begin{align}
B &= p_r^T A p_c \\ 
B &= L U \Leftrightarrow A = p_r L U p_c^T \\
\end{align}
```
We name
```math
\begin{align}
L(tilde) &= p_r L \\
U(tilde) &= U p_c^T 
\end{align}
```
So in the equation  
```math 
b = L_s L_d U_d U_sx,  
``` 
$L_s = p_r^T L(tilde)_s$ and $U_s = U(tilde)_s p_c^T$.

### Choices when implementing
This leaves room for choices when implementing the algorithm. The important part is that the eliminated blocks end up in the bottom-right corner. Moving along the diagonal, we could e.g. permute the rows and columns of the diagonal all the way to the end when we encounter an eliminated diagonal block. We could also e.g. when meeting a non-eliminated block after an eliminated one, permute the rows and columns above the eliminated block row/col. 

Logically we move the entire row/col when we permute. However, implementation-wise it is not necessary to move the part of the row and column that has already been finally factorised. In practice we only have to permute the active part of the rows/cols.  

When contemplating this, I drew some figures enacting the different scenarios to convince myself of the validity of the different result factorisations. Here are the conclusions I drew:
- These are all valid ways of performing LU factorisation with fill-in elimination
- Some blocks are placed differently in the different LU matrices. However, they contain the same as their friends with the same block number and when multiplying permuted L and permuted U, they will result in the same A. It will just depend on permutations.
- The version closest to the linear algebra, is the one where we permute full rows/cols and move the eliminated blocks all the way to the bottom-right corner
- It is a very useful property that we can choose to either permute the full rows/cols vs only active rows cols and also how far we want to move the eliminated blocks. This makes implementation possibilities great
- It is not necessary to permute the full rows/col and move the eliminated blocks all the way to the far corner. My implementation utilises this

### Solving the equation in my implementation
In my implementation I do not physically permute the rows/cols. However this results in some U blocks will be placed in L and opposite. Therefore regular library trisolve cannot be used. However, we can (easily) solve this by implementing a check if a block is lower or upper and keep track of this during the factorisation.   

I wrote more about my implementation in "Implementing backwards Schur's updating".
