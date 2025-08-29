## The structure of the block matrices
1. The block matrix is square
3. All blocks in the same block row slice has the same number of local rows and all the blocks in the same block column slice has the same number of local columns. This means that the diagonal blocks will always be square - but the non-diagonal blocks can be rectangular. 
4. The block structure is symmetric
5. The matrix itself is not symmetric 

***
## What properties does our data structure need in order to perform a block LU factorisation (without fill-ins for now)?
1. Find and access diagonal blocks (A_11)
2. Access blocks on the same row/column as the current diagonal block (A_21 and A_12)
3. Access blocks that intersect the blocks on the same row/column as the current diagonal block (A_22)  
4. Information about the size of the blocks

With access, I mean that we must be able to identify the correct block in the block matrix by e.g. a block index, and then find the data of the dense matrix stored in that block. 

If all the data was stored flattened, we would need the size of each block and the block index offset to find the data of the correct matrix.
Since we know blocks in the same row, will have the same number of rows and same principle for columns, we don't have to save the size for each block. Instead we could look-up the sizes of a specific block slice.   

A great priority for now is the easy access to the blocks. Because the storage of each block will be the heavy weight, it will be fine to store a couple of extra integers per block. 
 
***
## Column-major vs. row-major
In fortran, arrays are stored column-major. BLAS and LAPACK also assumes column-major storage. Also CUBLAS. In C, arrays are stored row-major but I think it will still be nice to force the column-major format on them, because we will be using BLAS routines. 

***
## Block CSC format
A idea for how to represent the block sparse matrices, could be the block CSC format.  
We then store:     
`block_values`: list of dense blocks, each of size b × b  
`block_row_indices`: row index of each block (in block units)  
`block_col_ptr`: index in `block_values` where each block column starts  

However, it would be nice to have easier access to the blocks with a dedicated block index used for lookup. As mentioned earlier, we do not need to keep the data structure to a bare minimum, since the storage of the blocks will take up the most computational space. 

Therefore, we could kind of combine the CSC and CSR format to be able to look-up blocks in both directions. 

