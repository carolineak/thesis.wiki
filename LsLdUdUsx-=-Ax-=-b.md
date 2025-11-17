When we perform the LU factorisation using the compress and eliminate algorithm, we end up with a dense matrix which will represent the down left corner of the LU factorised matrix. This means that our factorised matrix will be split up in four factors $A = L_s L_d U_d U_s$.   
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

### Why can we move the dense matrix to the bottom-left corner?
The previous holds, because $A_d$ is in the bottom-left corner and therefore we can just dense LU factorise it as the last step in the recursive algorithm.   
We want to permute the rows of the matrix A, such that the non-eliminated rows are before and above the eliminated rows.
(Insert example picture of A and B)   
A is the matrix before permuting and B is after. B we can correctly LU factorise to two triangular matrices. 
```math
A = p_r p_r^T A p_c p_c^T
```
This holds because the pivot vectors are uniform. When pivoting, we get the matrix on the form B, where it can be factorised.
```math
\begin{equation}
B = p_r^T A p_c \\ 
B = L U \Leftrightarrow A = p_r L U p_c^T \\
L(tilde) = p_r L, U(tilde) = U p_c^T 
\end{equation}
```
So in the equation $b = L_s L_d U_d U_sx$, $L_s = p_r^T L(tilde)_s$ and $U_s = U(tilde)_s p_c^T$.

### Effects on implementation
This is very important to note when we want to solve systems using the computed LU. Implementation-wise regular trisolve cannot be used, because some U blocks will be placed in L and opposite. However, we can (easily) solve this by implementing a check if a block is lower or upper and keep track of this during the factorisation. 
