Let $$ A = \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix}. $$
Then, we perform a blok LU $$ A_{11} = P_1 L_{11} U_{11}. $$
Inserting the factorized $A_{11}$ into $A$ and factorizing yields $$ A=\bar{P}_1 L_1 A^{(2)} U_1, $$
where $$\bar{P}1 = \begin{bmatrix} P{1} & \\ & I \end{bmatrix}, \quad L_1 = \begin{bmatrix} L_{11} & \\ A_{21} U_{11}^{-1} & I\end{bmatrix}, \quad U_1 = \begin{bmatrix} U_{11} & \\ L_{11}^{-1} P^T A_{12} & I \end{bmatrix}, $$
and $$A^{(2)} = \begin{bmatrix} I & \\ & A_{22} - L_{21} U_{12} \end{bmatrix} = \begin{bmatrix} I & \\ & S_{22} \end{bmatrix}.$$
Thus, we can then continue the factorization $$ S_{22} = P_2 L_{22} U_{22},$$
Leading to the factorization $$A = \bar{P}_1 L_1 \bar{P}_2 L_2 U_2 U_1,$$
where $$\bar{P}2 = \begin{bmatrix} I & \\ & P{22}\end{bmatrix}, \quad L_2 = \begin{bmatrix} I & \\ & L_{22}\end{bmatrix}, \quad U_2 = \begin{bmatrix} I & \\ & U_{22}\end{bmatrix}.$$
It is possible to solve systems of equations with this chain of factors, since $L_k$ and $U_k$ are triangular and $P_k$ is unitary.  However, it is possible to utilize that the permutation matrices are unitary to compute a LU factorization of "standard form", using:
$$\begin{bmatrix} L_{21} & P_2 L_{22}\end{bmatrix} = P_2 \begin{bmatrix} P_2^T L_{21} & L_{22}\end{bmatrix}.$$
Therefore,  we can write  $$A = \bar{P}_1 L_1 \bar{P}_2 L_2 U_2 U_1 = \bar{P}_1 \bar{P}_2 \tilde{L}_1 L_2 U_2 U_1 = P L_1 L_2 U_1 U_2,$$
where $$\tilde{L}_1 = \bar{P}_2^T L_1 \bar{P}_2$$
and the permutation matrix can be  simplified to $$P = \begin{bmatrix} P_1 & \\ & P_2\end{bmatrix}.$$