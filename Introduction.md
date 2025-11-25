Here is an idea for an outline for my introduction   
And remember: Context, gap, innovation, problem statement, method, evaluation

## Outline
* Motivation. Why does this matter?
  * Real-world applications
  * Which computational or theoretical challenges motivate my work?
* Theoretical background. Only conceptual
  * Block sparse LU factorisation, compress and eliminate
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

## First draft of introduction
### Context
Modern antenna analysis, especially for space applications, must combine high accuracy with practical computational efficiency. Spaceborne antennas operate under strict performance requirements, where even small modelling errors can compromise communication over long distances. This makes reliable electromagnetic simulation an essential part of the design process. Computational electromagnetics provides the tools for this task, allowing engineers to study complex antenna behaviour before any hardware is built.

Among these tools, full-wave methods are widely used because they solve Maxwell’s equations directly and offer a high level of fidelity. One of the most established approaches is the Method of Moments (MoM), which reformulates the electromagnetic problem into a system of equations that can be solved numerically. MoM is valued for its accuracy and versatility, but it also leads to large, dense systems that become expensive to handle as antenna models grow.

To make these simulations more scalable, acceleration techniques have been developed to reduce the computational load without sacrificing accuracy. A prominent example is the Multi-Level Fast Multipole Method (MLFMM), which helps MoM handle electrically large or detailed structures more efficiently. Together, these methods form the foundation of modern antenna analysis, where the goal is to achieve high accuracy while keeping computations manageable — a balance that is especially important in space applications.

### Gap
Even with well-established methods for electromagnetic simulation, efficiently solving the resulting large linear systems remains a major challenge. Many of these systems are sparse and structured, yet classical LU factorisation often disrupts this structure through fill-ins—new nonzero elements, or even whole nonzero blocks, that appear during factorisation. These fill-ins increase memory use, slow down computations, and can quickly dominate the overall cost of the solve. As a result, LU factorisation becomes significantly less attractive for very large problems, even when the original matrix is highly structured.

Several strategies exist for reducing fill-ins, but many introduce extra overhead or rely on assumptions that do not fit general MoM or MLFMM workflows. Methods like the “Compress and Eliminate” approach offer a more systematic way to handle fill-ins, yet they have not been studied in block-sparse contexts or on GPU hardware. This leaves an open question: how to design a block-sparse LU method that manages fill-ins effectively and is suitable for GPU offloading.

### Innovation
This thesis addresses this question by examining block sparse LU factorisation from both an algorithmic and a hardware-aware perspective. A key part of the work focuses on how fill-ins form, how they propagate through the factorisation, and how they can be eliminated to preserve sparsity inspired by ideas from the “Compress and Eliminate” method. The thesis also investigates how this block-sparse structure can guide GPU offloading. The goal is to identify which computational kernels benefit most from acceleration. 

By combining insights into fill-in behaviour with hardware-conscious design, the work aims to make block-sparse LU both more efficient and more scalable. In doing so, the thesis contributes practical insights into accelerating the LU factorisation that large-scale electromagnetic simulations rely on, helping bridge the distance between established numerical methods and their real-world performance in demanding applications.


## Sources for the introduction
* [3] Method of moments
* [4] Galerkin discretisation
* [12-17] MLFMM
* [18] GMRES
* [19] Combining higher-order basis functions with MLFMM
* [25-27] Hierarchical matrices


