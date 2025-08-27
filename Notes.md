## What properties does our data structure need in order to perform a block LU factorisation (without fill-ins)?
1. Find and access diagonal blocks (A_11)
2. Access blocks on the same row/column as the current diagonal block (A_21 and A_12)
3. Access blocks that intersect the blocks on the same row/column as the current diagonal block (A_22)
With access, I mean that we must be able to identify the correct block in the block matrix by e.g. a block index, and then find the data of the dense matrix stored in that block. 

If all the data was stored flattened, we would need the size of each block and the block index offset to find the data of the correct matrix. 

***

## Assumptions in order to simplify the problem
1. The block matrix is square
2. The blocks are also square
3. All the blocks have the same size
4. The block structure is symmetric
5. The matrix itself is not symmetric 