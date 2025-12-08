## Plan
EM scattering
* Given E_i (incedent field)
* Find E_s (scattered field)
* How? -> Maxwells equations (find current J)
   
Numerical solution of Maxwells equations
* Integral form
* Discretise -> Mesh + galerkin
* N basis functions
* Result: N x N dense matrix 
   
Accelerated with MFLMM 
* Sparse near interactions and dense far interactions
* MLFMM depends on iterative solver such as GMRES
* Need a good preconditioner to ensure convergence
