## Second draft of introduction
Modern antenna analysis, especially for space applications, must combine high accuracy with practical computational efficiency. Spacebourne antennas must maintain signal across distances of tens of thousands kilometers, where small design inaccuracies can lead to significant power loss or bad link quality. Since iterative physical prototyping in manufactured space environments is costly, testing becomes impractical. Instead, manufacturers often rely on simulations to design and validate their products. Computational electromagnetics provides the tools for simulating, allowing engineers to study complex antenna behaviour before any hardware is built.

Among these tools, full-wave methods, which models the complete electromagnetic field interactions, are widely used because they solve Maxwell’s equations directly. One of the most established approaches is the Method of Moments (MoM), which reformulates the electromagnetic problem into a system of equations that can be solved numerically. MoM is valued for its accuracy and versatility, but it also leads to large, dense systems that become expensive to handle as antenna models grow. With O(n) unknowns, this will lead to a O(n^2) memory use and a classic LU factorisation of such a system would take O(n) time. 

To make these simulations more scalable, acceleration techniques have been developed to reduce the computational load without sacrificing accuracy. A key breakthrough is the Multi-Level Fast Multipole Method (MLFMM), which accelerates MoM simulations by avoiding the explicit formation of the full dense system matrix. Instead, it separates interactions into two categories: near-field interactions, which involve basis functions that are geometrically close, and far-field interactions, which involve elements that are well separated. As a result, the overall system resembles a matrix with a sparse near-field component and a dense far-field component. This method reduces the memory complexity from O(n^2) to O(n log n) and only performs O(n log n) matrix-vector products. 

In practice, MLFMM is combined with an iterative solver, whose performance can deteriorate severely for ill-conditioned systems and even, in some cases, fail to converge. This makes robust preconditioning a crucial component of the overall solution strategy and an important focus of this thesis. In particular, we consider LU factorisation as an attractive choice for constructing such a preconditioner.

LU factorisation provides a direct method for solving large linear systems. However, even though many of these systems are sparse and structured, classical LU factorisation often disrupts this structure through fill-ins—new nonzero elements, or even whole nonzero blocks, that appear during factorisation. These fill-ins increase memory use, slow down computations, and can quickly dominate the overall cost of the solve. As a result, LU factorisation becomes significantly less attractive for very large problems, even when the original matrix is highly structured.

The work of this thesis has found inspiration in the article ""Compress and eliminate" solver for symmetric positive definite sparse matrices" by Sushnikova and Oseledets. The article proposes a way of handling these fill-ins by compressing and eliminating them and hence, preserving the sparsity pattern. The “Compress and Eliminate” approach offers a more systematic way to handle fill-ins, yet it have not been studied in block-sparse contexts or on GPU hardware. This leaves an open question: how to design a block-sparse LU method that manages fill-ins effectively and is suitable for GPU offloading.

This thesis addresses this question by examining block sparse LU factorisation from both an algorithmic and a hardware-aware perspective. The overall goal of this thesis will be to perform an exploratory study of block sparse LU factorisation. By exploring this, we aim to understand the algorithm to an extent, where we can determine which computations benefit most from GPU acceleration. This is investigated by applying the algorithm to real antenna test cases and analysing the resulting performance and behaviour.

The topics covered in this thesis are:
* Covering the fundamentals of block sparse LU factorisation
* Exploring the behaviour of fill-ins and how they can be eliminated to preserve sparsity, inspired by ideas from the “Compress and Eliminate” method
* Determining which computational kernels benefit from GPU offloading

The main novel contributions of this thesis are… ?? In addition, the thesis provides the reader with a clear way of implementing block sparse LU factorisation with fill-in elimination on CPU (and potentially GPU), which is not readily available in current literature.

By combining insights into fill-in behaviour with hardware-conscious design, the work aims to make block sparse LU both more efficient and more scalable. In doing so, the thesis contributes practical insights into accelerating the LU factorisation that large-scale electromagnetic simulations rely on, helping bridge the distance between established numerical methods and their real-world performance in demanding applications.

## Outline
* Motivation. Why does this matter?
  * Real-world applications
  * Which computational or theoretical challenges motivate my work?
* Theoretical background
* Problem statement. So which specific challenges do i address in this project?
  * What is missing in current methods?
  * What is my main objectives? Hypotheses?
* What is my contributions?
  * Theoretical: Explored block sparse LU factorisation using the compress and eliminate algorithm, something about pivoting
  * Algorithmic: Implementation, offloading to GPU
  * Experimental: Tested validation, performance
* Methods
  * What is my approach? Theoretical analysis, algorithm design, implementation, and validation
  * Framework, C, CUDA
* Structure
  * Chapter 1 describes... and so on

Remember: Context, gap, innovation, problem statement, method, evaluation

## Sources for the introduction
* [3] Method of moments
* [4] Galerkin discretisation
* [12-17] MLFMM
* [18] GMRES
* [19] Combining higher-order basis functions with MLFMM
* [25-27] Hierarchical matrices


