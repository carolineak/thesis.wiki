We would of course like to check that my computed block sparse LU factorisation is correct. Some options for doing that might be 
- to compare the $L$ and $U$, with an $L$ and $U$ from a identical dense matrix. However, with pivoting these will not be comparable. The rows in the blocks in the block sparse version will be pivoted locally, while the dense LU factorisation will pivot the rows globally. 
- to reconstruct $A$ from both the sparse LU and the dense LU and compare that $A$ is identical. 
- to compute $b = Ax$ and $b = pLUx$ and check that the solutions are identical. This is very practical, because we do not need to use and store a dense version of the matrix. 
So, we'll go with the last option.

## Computing $b = Ax$
To compute b, we will have to compute the matrix-vector product of $Ax$. For this we have made a function `sparse_matvec`, where a block sparse matrix can be applied to a dense vector. 

## Computing $b = pLUx$ 
We will first apply $U$ to $x$.  
$$
\begin{bmatrix} a & b \\ c & d \end{bmatrix}
$$