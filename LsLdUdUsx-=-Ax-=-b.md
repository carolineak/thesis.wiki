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