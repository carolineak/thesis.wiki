## LU factorisation
LU factorisation is a classical decomposition technique in numerical linear algebra in which a matrix $A$ is expressed as the product $A=LU$, where $L$ is lower triangular and $U$ is upper triangular. This transformation mirrors the steps of Gaussian elimination: the multipliers used to eliminate entries below the diagonal form the entries of $L$ while the resulting upper triangular system forms $U$. With appropriate pivoting, LU factorisation provides a stable and efficient foundation for solving linear systems using forward substitution to apply $L^{-1}$ and backward substitution by applying $U^{-1}$.

This project will focus on the blocked variant of the LU factorisation. 
Blocked algorithms are often used in high-performance computing. This makes us able to use efficient BLAS operations such as matrix-matrix computation. 

## Block sparse LU factorisation with Schur's complement
The core of this project is the block LU factorisation using Schur's complement. Here is the the math behind the baseline version with pivoting and without fill-ins. For the baseline implementation of the LU factorisation, we will only expect matrices which have a block pattern where fill-ins are not produced. 

Let A is C^nxn be a non-singular matrix that can be partitioned into a 2x2 grid:
```math
A = 
\begin{bmatrix}
A_{11} & A_{12}\\
A_{21} & A_{22}
\end{bmatrix}
```

We isolate the active block matrix at each step:
```math
\begin{bmatrix}
A_{11} & A_{12}\\
A_{21} & A_{22}
\end{bmatrix}
=
\begin{bmatrix}
pL_{11} & \\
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

## Solving linear systems with LU
Having factorised A we can use the factors to solve linear systems on the form:
```math
\begin{bmatrix}
L_{11} & \\
L_{21} & L_{22}
\end{bmatrix}
\begin{bmatrix}
U_{11} & U_{12} \\
& U_{22}
\end{bmatrix}
\begin{bmatrix}
x_1 \\
x_2
\end{bmatrix}   
=
\begin{bmatrix}
b_1 \\
b_2
\end{bmatrix} 
```
where B is Cnxm and X is Cnxm. First we perform forward substitution using the lower triangular factor L by solving the following equations:
```math
\begin{bmatrix}
L_{11} & \\
L_{21} & L_{22}
\end{bmatrix}
\begin{bmatrix}
y_1 \\
y_2
\end{bmatrix}   
=
\begin{bmatrix}
b_1 \\
b_2
\end{bmatrix} 
```
which has the solution
```math
y_1 = L_{11}^{-1} b_1
y_2 = L_{22}^{-1}(b_2 - L_{21}y_1)
```
$y_1$ is computed directly from block 11, while $y_2$ is derived by considering the contribution from the previously computed $y_1$. 
Now, we backward substitute using the upper triangular factor U to solve the system
```math
\begin{bmatrix}
U_{11} & U_{12} \\
& U_{22}
\end{bmatrix}
\begin{bmatrix}
x_1 \\
x_2
\end{bmatrix}   
=
\begin{bmatrix}
y_1 \\
y_2
\end{bmatrix} 
```
which has the solution 
```math
x_1 = U_{22}^{-1} y_2
x_2 = U_{11}^{-1}(y_1 - U_{21}x_2)
```
$x_2$ is calculated first, so we can compute $x_1$ by updating $y_1$ with $U_{12}x_2$

***
## Proof of correctness of Block sparse LU factorisation with Schur's complement
The core of this project is the block LU factorisation using Schur's complement. Here is the the math behind the baseline version with pivoting and without fill-ins. For the baseline implementation of the LU factorisation, we will only expect matrices which have a block pattern where fill-ins are not produced. 

We isolate the active block matrix at each step:
```math
\begin{bmatrix}
A_{11} & A_{12}\\
A_{21} & A_{22}
\end{bmatrix}
=
\begin{bmatrix}
pL_{11} & \\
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

f LU factorisation with partial pivoting
### Proof
Proposition: LU_sparse($A$) = ($p, L, U$), then A = pLU.. 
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
As I see it, we just diagree on the property of LU_dense(A).  
  
There is a implementation wise difference in $A_{11} = pL_{11}U_{11}$ vs. $pA_{11} = L_{11}U_{11}$. Choosing the first version will lead to the equation $U_{12} = L_{11}^{-1}p^{T}A_{12}$, while the second will lead to $U_{12} = L_{11}^{-1}pA_{12}$. Both are algebraically correct, but depends on the way we implement it. 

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

***
## Fill-ins
During sparse LU, new nonzeros appear in $L$ and $U$ that were zero in $A$. Similarly, in block sparse LU, whole new nonzero blocks may appear. These fill-ins will make the result more dense and potentially dominate the storage and computation time. 

One approach to handling these fill-ins would be identify where the fill-ins will appear and then allocate storage accordingly. A method, could be to discover the fill-ins statically before computing LU. Then we could allocate the memory for these blocks previously and factorise without thinking of them. However, the goal of this project is not to handle the fill-ins the standard way of block sparse LU factorisation, but to get rid of them, so we can keep the original block sparsity pattern of the matrix. 