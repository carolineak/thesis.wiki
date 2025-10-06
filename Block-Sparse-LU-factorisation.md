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

When factorising $A_{11}$, we will permute the rows and end up with the local factorisation $A_{11} = pL_{11}U_{11}$. The same row swaps must also act on the rest of the active block row, so that $A_{12} = pL_{11}U_{12}$. When solving for $U_{12}$ in this equation, we must apply the inverse of the pivot vector, like this $U_{12} = L_{11}^{-1}p^{T}A_{12}$. This way we propagate the row swaps of the diagonal blocks to the whole block row to the right.  
Blocks below the active diagonal block, $A_{21}$ contain rows from other block rows and therefore are the row permutations $p$ not relevant here and $L_{21} = A_{21}U_{11}^{-1}$ needs no permutation.  
Note: We need only apply $p$ to the active part of the block row to the right, since the block to the left are already factorised and finished.  


***
## Proof of correctness of LU factorisation with partial pivoting
### Proof of LU_sparse($A$) = ($A_L, A_U$)  
By definition we have  
1. LU_dense($A_{11}$) = ($L_{11}, U_{11}, p$)  
2. $L_{21} = A_{21}U_{11}^{-1}$
3. $U_{12} = L_{11}^{-1}p^{T}A_{12}$
4. $S = A_{22} - L_{21}U_{12}$
5. LU_sparse($S$) = ($S_L, S_U$)

We need to show  
a. $A_{11} = pL_{11}U_{11}$  
b. $A_{21} = L_{21}U_{11}$  
c. $A_{12} = pL_{11}U_{12}$  
d. $A_{22} = S_LS_U + L_{21}U_{12}$  
  
LU_dense($A_{11}$) = ($L_{11}, U_{11}, p$) has the property $A_{11} = pL_{11}U_{11}$. Thus, we have (a) by applying (1).  
From (2) we have $L_{21}U_{11} = A_{21}U_{11}^{-1}U_{11} = A_{21}$, this (b) holds.   
From (3) we have $pL_{11}U_{12} = pL_{11}L_{11}^{-1}p^{T}A_{12} = A_{12}$, thus (c) holds.   
By applying induction to (5) we have $S = S_LS_U$. From (4) we have $S_LS_U + L_{21}U_{12} = S + L_{21}U_{12} = A_{22} - L_{21}U_{12} + L_{21}U_{12} = A_{22}$, thus (d) holds.   
QED.   
  
Note to proof: This is a proof of the block sparse LU factorisation, which returns the triangular matrices $L$ and $U$. Inside the algorithm a dense LU factorisation is applied, which returns the triangular matrices $L$, $U$ and a local pivot vector $p$. This pivot vector stems from the active diagonal block matrix and is only applied to this block and the active blocks in the same block row - not any blocks below this.   
LU_sparse will also return a permutation, but this will be a concatenation of all the local pivot vectors and can not be applied as a full permutation to the full matrix.  

### Reply to Martins proof
As I see it there are two main differences in our proofs.   
(1)    
The first one is the difference in $A_{11} = pL_{11}U_{11}$ vs. $pA_{11} = L_{11}U_{11}$. Choosing the first version will lead to the equation $U_{12} = L_{11}^{-1}p^{T}A_{12}$, while the second will lead to $U_{12} = L_{11}^{-1}pA_{12}$. Both are algebraically correct, but depends on the way we implement it. 

So, we have these two different conventions
1. Permute the input:  
   $pA_{11} = L_{11}U_{11}.$  
   Here the permutation $p$ acts on $A_{11}$ before factorisation.

2. Attach the permutation to the factors:  
   $A_{11} = pL_{11}U_{11}.$  
   Here $p$ is written on the right-hand side, meaning the product $L_{11}U_{11}$ is row-permuted by $p$ to match $A_{11}$.

They are algebraically equivalent. They differ only in where the permutation is written. Since $p^{-1}=p^{T}$ for permutation matrices,
```math
pA_{11}=L_{11}U_{11}\;\Longleftrightarrow\;A_{11}=p^{T}L_{11}U_{11},\qquad
A_{11}=pL_{11}U_{11}\;\Longleftrightarrow\;p^{T}A_{11}=L_{11}U_{11}.
```
The two conventions will lead to different equations for updating the rest of the blocks on the active block row and computing $U_{12}$.
```math
\begin{aligned}
  &\text{If } p\,A_{11}=L_{11}U_{11}:&& L_{11}U_{12}=p\,A_{12}\;\Rightarrow\;U_{12}=L_{11}^{-1}(p\,A_{12}).\\
  &\text{If } A_{11}=p\,L_{11}U_{11}:&& L_{11}U_{12}=p^{T}A_{12}\;\Rightarrow\;U_{12}=L_{11}^{-1}(p^{T}A_{12}).
\end{aligned}
```
In conclusion, numerically these are the same computation, but the difference in implementation is using $p$ in the equation versus applying $p^{T}$ to the stored data.    
  
(2)   
As I see it, Martin uses two pivot vectors $p1$ and $p2$, where $p2$ is applied to $A_{21}$ and $A_{22}$. As I understand the algorithm, we only apply pivoting to the blocks in the active block row (row 1), since it stems from having to pivot when performing dense LU factorisation on the active diagonal block matrix ($A_{11}$). Therefore I only have one pivot vector $p$, which is created in LU_dense($A_{11}$) = ($L_{11}, U_{11}, p$).  

***
## Fill-ins
During sparse LU, new nonzeros appear in $L$ and $U$ that were zero in $A$. Similarly, in block sparse LU, whole new nonzero blocks may appear. These fill-ins will make the result more dense and potentially dominate the storage and computation time. 

One approach to handling these fill-ins would be identify where the fill-ins will appear and then allocate storage accordingly. A method, could be to discover the fill-ins statically before computing LU. Then we could allocate the memory for these blocks previously and factorise without thinking of them. However, the goal of this project is not to handle the fill-ins the standard way of block sparse LU factorisation, but to get rid of them, so we can keep the original block sparsity pattern of the matrix. 

***
## Compress and eliminate fill-ins
My work has found inspiration in the article ["Compress and eliminate" solver for symmetric positive definite sparse matrices](https://arxiv.org/pdf/1603.09133) by Sushnikova and Oseledets.  

### Idea of the algorithm:
We perform LU factorisation with Schur's complement on a block sparse matrix. When fill-ins appear we do not handle them the traditional way. Instead we we want to compress and eliminate them. The core of idea of the algorithm is the same, whether we compress the fill-ins or not. When a fill-in appears we save it in an auxiliary dense matrix. This means that we end up with a dense matrix on the side. If this matrix is sparse, we can perform the algorithm on this matrix. In the end, the dense matrix will be small enough to LU factorise as a standard dense matrix. It is important to note that the matrix in the end, will have constant size. 
The big difference between compressing or not, will be that when we compress, we will move less to the dense matrix and thereby get a smaller dense matrix, that we have to factorise in the end. 

So to summarise: run the algorithm -> end up with dense -> if sparse, we do it again -> in the end we end up with small constant size dense
  
Pros to "compress and eliminate":  
* We preserve the sparsity pattern of the original matrix
* Fill-ins will not create other fill-ins, since they will be eliminated dynamically
* When compressing, we sacrifice accuracy, to instead gain higher speed and lower memory use

### Why is Ticra interested in this approach?
* Ticra uses hierarchical matrices
* Look at the article: _insert link_
* For this project we are taking the hierarchical level out of the equation. In the article, this means that we are only working on the red layer of the matrices

### First version of handling fill-ins
For the first version, we do not compress the fill-ins. Since there is not room for the extra blocks in the data structure, we save them in a dense matrix on the side. The blocks, which rely on computations using the fill-in blocks, will also be moved to the fill-in matrix and not processed in the original matrix.    

Here it is important to note that we do not gain a full correct LU factorisation from this approach. We will need to also LU factorise the dense fill-in matrix and apply both the sparse LU and the dense LU in order to compute $b = Ax$.  
When computing $b = Ax$, we will compute $b = L_sL_dU_dU_sx$. 

For the very first iteration of this approach, we saved the fill-in blocks and their relying blocks on their exact block location in a dense identity matrix. However, it is not necessary so store that much. We need only store the dense blocks in a filled-out dense matrix. This means that we must do two iterations of the LU factorisation: One for establishing the size of the dense matrix and a second one for filling it.

Let me emphasize, for this first iteration, the goal is remove the fill-ins from the LU factorisation in order to preserve the sparsity pattern. This will of course lead to a sparse LU decomposition lacking blocks necessary for correctness, but these blocks will be applied as dense factors. The next step will be to not only eliminate these fill-ins, but compress them, so that we by compressing can get an approximation close to the correct LU factorisation.  

So a con of this version is, that we end up with a possibly large dense matrix. However, then we can run the algorithm again and finally end up with small enough dense matrix. 