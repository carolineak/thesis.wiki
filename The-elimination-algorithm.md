LU factorisation can be performed in many ways and there does not exist only a unique L and U for each matrix A. This is why it is an interesting topic to work on. 

A common problem of the classic blocks sparse LU factorisation, is the occurrence of fill-ins. During sparse LU, new nonzeros appear in $L$ and $U$ that were zero in $A$. Similarly, in block sparse LU, whole new nonzero blocks may appear. These fill-ins will make the result more dense and potentially dominate the storage and computation time. 

My work has found inspiration in the article ["Compress and eliminate" solver for symmetric positive definite sparse matrices](https://arxiv.org/pdf/1603.09133) by Sushnikova and Oseledets. The article proposes a way of handling these fill-ins by compressing and eliminating them. This project has drawn inspiration from their idea of eliminating, while compressing will be left as future work. 

This project will center around the algorithm, which I will from now on refer to as the elimination algorithm. Building upon Sushnikova and Oseledets work, this project will expand upon details of the algorithm and examine different choices that could be made - both from a point of just curiosity but also a point of eventually implementing on GPU. 

### Basic idea of the elimination algorithm
We perform LU factorisation with Schur's complement on a block sparse matrix. Instead of saving fill-ins and handling them throughout the algorithm, we eliminate them and the blocks that rely on them from the computation. When a fill-in appears we save it in an auxiliary dense matrix. The fill-ins and the blocks that rely on the fill-ins will be denoted "eliminated blocks". The eliminated blocks will throughout the algorithm, be permuted to the bottom-right corner and from there moved to the dense matrix. This means that we end up with a dense matrix on the side, that consists of fill-ins, blocks that rely on fill-ins and possible some zero-blocks depending on the sparsity pattern of A. 

Let me add another way of thinking of the elimination algorithm. The whole point is that instead of handling fill-ins during the factorisation, we push them to the very end of the computation, such that the final recursive step which is to factorise A22, will be to factorise these skipped blocks. This is successful, because the final A22 factorisation can just be a regular dense factorisation that will not create new fill-ins and will actually nullify the fill-ins due to the properties of the block sparse LU factorisation. 
  
Pros to LU with elimination:  
* We preserve the sparsity pattern of the original matrix
* Fill-ins will not create other fill-ins

### Linear algebra supporting the algorithm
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

### Why and how can we move the dense matrix to the bottom-left corner?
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

### The recursive algorithm can be used recursively
For large, sparse matrices, if might happen that the dense matrix $A_d$ is actually sparse. Then we can perform the LU with elimination algorithm again on $A_d$. In the end, the dense matrix will be small enough to LU factorise as a standard dense matrix. It is important to note that the matrix in the end, will have constant size.   
So to summarise: run the algorithm -> end up with dense -> if sparse, we do it again -> in the end we end up with small constant size dense

### The compressing part (future work)
The core of idea of the algorithm is the same, whether we compress the fill-ins or not. That is why I have chosen to focus of the elimination part and leave the compressing for the future. The fundamental difference between compressing or not, will be that when we compress, we will move less to the dense matrix and thereby get a smaller dense matrix, that we have to factorise in the end.   
When compressing, we sacrifice accuracy, to instead gain higher speed and lower memory use

### Why is Ticra interested in this approach?
* Ticra uses hierarchical matrices
* Look at the article: ["Accuracy Directly Controlled Fast Direct Solution of General H2 -Matrices and Its Application to Solving Electrodynamic Volume Integral Equations"](https://arxiv.org/pdf/1703.06155)
* For this project we are taking the hierarchical level out of the equation. In the article, this means that we are only working on the red layer of the matrices