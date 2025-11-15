When fill-ins occur, we move the fill-in and the blocks that will rely on the data in this fill-in to a dense matrix A_d. This dense matrix will in theory be moved to the bottom-right corner of the matrix as we move along the diagonal. 
This means that when fill-ins do not occur in consecutive rows/cols, we must perform the Schur's complement update "backwards" if blocks in L_21 and U_12 exists that will lead to a Schur's complement in one of the blocks moved to A_d. 

### What happens theoretically? (Said with my words)
In the algorithm when moving on the the next diagonal block, we either skip it if it is a row/col that received a fill-in or we factorise it and the rest of the matrix. If previously a fill-in row/col has occurred, we must move the diagonal and is corresponding L_21 and U_12 up above and to the left of A_d. When this happens, blocks that were previously a part of L is now a part of U. This is very important to remember, when we eventually want to use the LU factorisation e.g. to solve LUx = b.
The now moved up blocks in L_21 and U_12 will now be used to compute S and it may be that some of the block that will be Schur's updated is a part of A_d. That's exactly how it should be, because A_d is now in theory below and the right of the current diagonal and therefore not finished LU factorised. 

### What happens in the actual implementation?
When actually implementing this, we do not want to move data in our matrix around. Instead we handle it with bookkeeping and a small flag array. This is both advantage because it can be expensive and laboursome to move the data around, but also because we can then just go through the algorithm recursively one diagonal block at a time, ensuring that we reach all of them in the right order.  
TODO: Write what i did!

