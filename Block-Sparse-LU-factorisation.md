## Block sparse LU factorisation with Schur's complement
The core of this project is the block LU factorisation using Schur's complement. Here is the the math behind the baseline version with pivoting and without fill-ins. For the baseline implementation of the LU factorisation, we will only expect matrices which have a block pattern where fill-ins are not produced. 

We isolate the active block matrix at each step:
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
Here, $A_{11}$ is the current diagonal block, $A_{12}$ is the blocks on the same block row to the right, $A_{21}$ is the blocks on the same block column below and $A_{22}$ is the trailing blocks where the new Schur's complement is formed. Under the no-fill assumption, all products $L_{21}U_{12}$ ​will land in am existing block position of $A_{22}$. $p$ is the row permutation of the local pivoting of $A_{11}$. 

For each of these block partitions, we compute these three steps:   
1) Diagonal block LU: $A_{11} = pL_{11}U_{11}$
2) Triangular solves: $L_{21} = A_{21}U_{11}^{-1}$ and $U_{12} = L_{11}^{-1}p^{T}A_{12}$
3) Schur's complement: $S = A_{22} - L_{21}U_{12}$

These steps will be performed $b$ times for a $b \times b$ block matrix, where $b$ is number of diagonal blocks. The partition window will slide along with the diagonal until we reach the last diagonal block, which will be LU factorised as the dense block it is.  

When factorising $A_{11}$, we will permute the rows and end up with the local factorisation $pA_{11} = L_{11}U_{11}$. The same row swaps must also act on the rest of the active block row, so that $pA_{12} = L_{11}U_{12}$. When solving for $U_{12}$ in this equation, we must apply the inverse of the pivot vector, like this $U_{12} = L_{11}^{-1}p^{T}A_{12}$. This way we propagate the row swaps of the diagonal blocks to the whole block row to the right.  
Blocks below the active diagonal block, $A_{21}$ contain rows from other block rows and therefore are the row permutations $p$ not relevant here and $L_{21} = A_{21}U_{11}^{-1}$ needs no permutation.  
Note: We need only apply $p$ to the active part of the block row to the right, since the block to the left are already factorised and finished. 

_note til pivot: 0 og S_
_substituer S med LU_


***
## Fill-ins
During sparse LU, new nonzeros appear in $L$ and $U$ that were zero in $A$. Similarly, in block sparse LU, whole new nonzero blocks may appear. These fill-ins will make the result more dense and potentially dominate the storage and computation time. 

One approach to handling these fill-ins would be identify where the fill-ins will appear and then allocate storage accordingly. A method, could be to discover the fill-ins statically before computing LU. Then we could allocate the memory for these blocks previously and factorise without thinking of them. However, the goal of this project is not to handle the fill-ins the standard way of block sparse LU factorisation, but to get rid of them, so we can keep the original block sparsity pattern of the matrix. 

***
## Compress and eliminate fill-ins
My work has found inspiration in the article ["Compress and eliminate" solver for symmetric positive definite sparse matrices](https://arxiv.org/pdf/1603.09133) by Sushnikova and Oseledets.  
  
Pros to "compress and eliminate":  
* By sacrificing some accuracy by compressing, we instead gain higher speed and lower memory use
* We preserve the sparsity pattern of the original matrix
* Fill-ins will not create other fill-ins, since they will be eliminated dynamically

_Idea of algorithm_
_- end up with dense -> if sparse, we do it again -> in the end we end up with small dense_
_- when compressed, we skip less_
_- the dense matrix in the end, will have constant size_

_- a con of first version is that we end up with large dense matrix _

_- Ticra uses hierarchical matrices_
_- i artiklen, arbejder vi kun på det røde lag_

#### First version of handling fill-ins
For the first version, we do neither compress nor eliminate (or do we just eliminate?) the fill-ins. Since there is not room for the extra blocks in the data structure, we save them in a dense matrix on the side. The blocks, which rely on computations using the fill-in blocks, will also be moved to the fill-in matrix and not processed in the original matrix.    

Here it is important to note that we do not gain a full correct LU factorisation from this approach. We will need to also LU factorise the dense fill-in matrix and apply both the sparse LU and the dense LU in order to compute $b = Ax$.  
When computing $b = Ax$, we will compute $b = L_sL_dU_dU_sx$. 

For the very first iteration of this approach, we saved the fill-in blocks and their relying blocks on their exact block location in a dense identity matrix. However, it is not necessary so store that much. We need only store the dense blocks in a filled-out dense matrix. This means that we must do two iterations of the LU factorisation: One for establishing the size of the dense matrix and a second one for filling it.

Let me emphasize, for this first iteration, the goal is remove the fill-ins from the LU factorisation in order to preserve the sparsity pattern. This will of course lead to a sparse LU decomposition lacking blocks necessary for correctness, but these blocks will be applied as dense factors. The next step will be to not only eliminate these fill-ins, but compress them, so that we by compressing can get an approximation close to the correct LU factorisation.  

 
