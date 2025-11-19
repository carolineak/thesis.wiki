There was many versions and choices to be made when implementing this. 

### Handling fill-ins by elimination (first version)
Since there is not room for the extra blocks in the data structure, we save them in a dense matrix on the side. The blocks, which rely on computations using the fill-in blocks, will also be moved to the fill-in matrix and not processed in the original matrix.    

Here it is important to note that we do not gain a full correct LU factorisation from this approach. We will need to also LU factorise the dense fill-in matrix and apply both the sparse LU and the dense LU in order to compute $b = Ax$.  
When computing $b = Ax$, we will compute $b = L_sL_dU_dU_sx$. 

For the very first iteration of this approach, we saved the fill-in blocks and their relying blocks on their exact block location in a dense identity matrix. However, it is not necessary so store that much. We need only store the dense blocks in a filled-out dense matrix. This means that we must do two iterations of the LU factorisation: One for establishing the size of the dense matrix and a second one for filling it.

Let me emphasize, for this first iteration, the goal is remove the fill-ins from the LU factorisation in order to preserve the sparsity pattern. This will of course lead to a sparse LU decomposition lacking blocks necessary for correctness, but these blocks will be applied as dense factors. In the article, the next step is to not only eliminate these fill-ins, but compress them, so that we by compressing can get an approximation close to the correct LU factorisation.  

So a con of this version is, that we end up with a possibly large dense matrix. However, then we can run the algorithm again and finally end up with small enough dense matrix. 

### Solving $b = L_sL_dU_dU_sx$ in my implementation
In my implementation I do not physically permute the rows/cols. However this results in some U blocks will be placed in L and opposite. Therefore regular library trisolve cannot be used. However, we can (easily) solve this by implementing a check if a block is lower or upper and keep track of this during the factorisation.   
