## Block LU factorisation with Schur's complement
The core of this project is the block LU factorisation using Schur's complement. Here is the the math behind the baseline version with pivoting and without fill-ins. For the baseline implementation of the LU factorisation, we will only expect matrices which have a block pattern where fill-ins are not produced. 

```math
\begin{bmatrix}
A_{11} & A_{12}\\
A_{21} & A_{22}
\end{bmatrix}
=
\begin{bmatrix}
L_{11} & \\
L_{21} & I
\end{bmatrix}
\begin{bmatrix}
I & \\
 & S
\end{bmatrix}   
\begin{bmatrix}
U_{11} & U_{12}\\
 & I
\end{bmatrix} 
```
So, to break it down we have to compute these steps   
1) $A_{11} = pL_{11}U_{11}$
2) $L_{21} = A_{21}U_{11}^{-1}$ and $U_{12} = L_{11}^{-1}p^{T}A_{12}$
3) $S = A_{22} - L_{21}U_{12}$

These steps will be performed $n$ times for a $n \times n$ matrix. The diagonal blocks will be $A_{11}$, $A_{12}$ will be the blocks on the same row as the diagonal block to the left and $A_{21}$ will be the blocks on the same column as the diagonal block downwards. $A_{22}$ will be the rest, where the Schur's complement will be computed. This pattern will move along with the diagonal until we reach the last diagonal block. 

***
## LU factorisation with low-rank compression fill-ins
