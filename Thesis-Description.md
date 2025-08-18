## Problem statement
This project seeks to examine sparse block LU factorisation and whether its performance can be enhanced by offloading computations to a GPU.

## Description of the project
Solving large linear systems of the form $Ax = b$ is a central task in scientific computing, especially when $A$ is large, sparse, and structured. While LU factorisation provides a direct method for solving such systems, it often leads to significant fill-in and high computational cost.

This project aims to investigate how GPU acceleration can be utilized to improve the performance of LU factorisation for block sparse matrices. The focus is on identifying computational kernels suitable for offloading, while minimizing memory bottlenecks.

To further reduce complexity, we will explore the integration of low-rank approximations into the factorisation process. These techniques aim to preserve sparsity by compressing blocks that are numerically low-rank, thus reducing fill-in and memory usage.

To evaluate the practical impact of these techniques, the resulting factorisation will be used as a preconditioner in the GMRES iterative solver, and its effect on convergence and runtime will be studied.

Finally, if time allows, we will investigate whether task-based parallelism on the GPU can be used to accelerate trailing Schur complement updates, which are typically bottlenecks in block-based sparse factorisations.

## Milestones
1. **Baseline Implementation**  
   Develop a CPU-based implementation of block sparse LU factorisation that incorporates low-rank compression to reduce fill-in and preserve sparsity.

2. **GPU Offloading of Computational Kernels**  
   Identify and offload performance-critical computational kernels (e.g., matrix multiplications, triangular solves) to the GPU. Assess speed-up and memory usage implications relative to the CPU baseline.

3. **Integration as GMRES Preconditioner**  
   Integrate the GPU-accelerated factorisation as a preconditioner within a GMRES iterative solver. Evaluate its impact on convergence behaviour and overall solver performance.

4. **Exploration of Task-Based GPU Parallelism**  
   Investigate the feasibility of using task-based parallelism on the GPU to accelerate Schur complement updates and/or other bottlenecks in the factorisation process.
