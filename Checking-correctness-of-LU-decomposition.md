We would of course like to check that my computed block sparse LU factorisation is correct. Some options for doing that might be 
- to compare the $L$ and $U$, with an $L$ and $U$ from a identical dense matrix. However, with pivoting these will not be comparable. The rows in the blocks in the block sparse version will be pivoted locally, while the dense LU factorisation will pivot the rows globally. 
- to reconstruct $A$ from both the sparse LU and the dense LU and compare that $A$ is identical. 
- to compute $b = Ax$ and $b = pLUx$ and check that the solutions are identical. This is very practical, because we do not need to use and store a dense version of the matrix. 
So, we'll go with the last option.

## Computing $b = Ax$
To compute b, we will have to compute the matrix-vector product of $Ax$. For this we have made a function `sparse_matvec`, where a block sparse matrix can be applied to a dense vector. 

## Computing $b = pLUx$ 
We will first apply $U$ to $x$ and then $L$ to $x$, where the pivot vector is a part of $L$.  
```math
1)
\begin{bmatrix}
U_{11} & U_{12}\\
 & U_{22}
\end{bmatrix}
\begin{bmatrix}
x_1\\
x_2
\end{bmatrix}
=
\begin{bmatrix}
z_1\\
z_2
\end{bmatrix}   
```

```math
2)
\begin{bmatrix}
p_1 L_{11} & \\
L_{21} & p_2 L_{22}
\end{bmatrix}
\begin{bmatrix}
z_1\\
z_2
\end{bmatrix}
=
\begin{bmatrix}
y_1\\
y_2
\end{bmatrix}   
= b
```

We have implemented a function `sparse_trimul`, that given an upper or lower argument, can apply a triangular block sparse matrix to a dense vector.  
The diagonal blocks are triangular and can be applied using trimul, while the non-diagonal blocks can be applied using regular matrix-vector multiplication. We must apply the diagonal first because ??. 
In the lower case, we must apply the inverse pivoting after using trimul on the diagonals. 

## Comparing the solutions
To compare the two solutions, we find the relative error in the difference between $b_1$ and $b_2$.   
$(||b_1 - b_2||)/(||b_1||)$


***
## Identity testing 
Another way I tested the correctness of my factorisation, was by applying it to the identity matrix and check that $LUI = A$. This was especially useful for debugging.

***
## Solving $pLUx = b$ and computing $b = Ax$
I have also implemented sparse trisolve for solving linear systems $Ax = b$, where $A$ is a LU factorised block sparse matrix. We can use the solution $x$ in $Ax = b$, where $A$ is the original unfactorised block sparse matrix, and see if we get the same $b$. 