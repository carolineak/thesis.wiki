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

These steps will be performed $b$ times for a $b \times b$ matrix, where $b$ is number of diagonal blocks. The diagonal blocks will be $A_{11}$, $A_{12}$ will be the blocks on the same row as the diagonal block to the left and $A_{21}$ will be the blocks on the same column as the diagonal block downwards. $A_{22}$ will be the rest, where the Schur's complement will be computed. This pattern will move along with the diagonal until we reach the last diagonal block. 

TODO: Write about pivoting

***
## And now with low-rank compression fill-ins
My work has found inspiration in the article ["Compress and eliminate" solver for symmetric positive definite sparse matrices](https://arxiv.org/pdf/1603.09133) by Sushnikova and Oseledets.  
  
Pros to "compress and eliminate":  
* By sacrificing some accuracy by compressing, we instead gain higher speed and lower memory use
* We preserve the sparsity pattern of the original matrix
* Fill-ins will not create other fill-ins, since they will be eliminated dynamically

#### First iteration of handling fill-ins
For the first iteration, we do not either compress or eliminate the fill-ins. Since there is not room for the extra blocks in the data structure, we save them at their correct placement in a dense identity matrix. The blocks, which rely on computations using the fill-in blocks, will also be moved to the fill-in matrix and not processed in the original matrix.  
When computing $b = Ax$, we will compute $b = L_sL_dU_dU_sx$. 

This way we discover the fill-ins dynamically while simultaneously factorising. Another method, could be to discover the fill-ins statically before computing LU. Then we could allocate the memory for these blocks previously and factorise without thinking of them. However, the "compress and eliminate" algorithm makes it redundant to know the placement of the fill-ins beforehand, since they will never be saved but instead compressed and eliminated. The algorithm saves us the space used for the fill-ins in the naive first iteration. 

TODO: Describe the math of how we do this