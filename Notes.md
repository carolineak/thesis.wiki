## What properties does our data structure need in order to perform a block LU factorisation (without fill-ins)?
1. Find and access diagonal blocks (A_11)
2. Access blocks on the same row/column as the current diagonal block (A_21 and A_12)
3. Access blocks that intersect the blocks on the same row/column as the current diagonal block (A_22)  

With access, I mean that we must be able to identify the correct block in the block matrix by e.g. a block index, and then find the data of the dense matrix stored in that block. 

If all the data was stored flattened, we would need the size of each block and the block index offset to find the data of the correct matrix. 

***
## Block CSC format
A idea for how to represent the block sparse matrices, could be the block CSC format.  
We then store:     
`block_values`: list of dense blocks, each of size b × b  
`block_row_indices`: row index of each block (in block units)  
`block_col_ptr`: index in `block_values` where each block column starts  

However, it would be nice to have easier access to the blocks with a dedicated block index used for lookup.

***
## Column-major vs. row-major
In fortran, arrays are stored column-major. BLAS and LAPACK also assumes column-major storage. Also CUBLAS.

***
## Assumptions in order to simplify the problem
1. The block matrix is square
2. The blocks are also square
3. All the blocks have the same size
4. The block structure is symmetric
5. The matrix itself is not symmetric 