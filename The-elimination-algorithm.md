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

### Handling fill-ins by elimination (first version)
Since there is not room for the extra blocks in the data structure, we save them in a dense matrix on the side. The blocks, which rely on computations using the fill-in blocks, will also be moved to the fill-in matrix and not processed in the original matrix.    

Here it is important to note that we do not gain a full correct LU factorisation from this approach. We will need to also LU factorise the dense fill-in matrix and apply both the sparse LU and the dense LU in order to compute $b = Ax$.  
When computing $b = Ax$, we will compute $b = L_sL_dU_dU_sx$. 

For the very first iteration of this approach, we saved the fill-in blocks and their relying blocks on their exact block location in a dense identity matrix. However, it is not necessary so store that much. We need only store the dense blocks in a filled-out dense matrix. This means that we must do two iterations of the LU factorisation: One for establishing the size of the dense matrix and a second one for filling it.

Let me emphasize, for this first iteration, the goal is remove the fill-ins from the LU factorisation in order to preserve the sparsity pattern. This will of course lead to a sparse LU decomposition lacking blocks necessary for correctness, but these blocks will be applied as dense factors. In the article, the next step is to not only eliminate these fill-ins, but compress them, so that we by compressing can get an approximation close to the correct LU factorisation.  

So a con of this version is, that we end up with a possibly large dense matrix. However, then we can run the algorithm again and finally end up with small enough dense matrix. 