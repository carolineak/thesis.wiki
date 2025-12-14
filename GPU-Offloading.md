# Thoughts on GPU offloading 
This is my kinda-organised thoughts

### Set-up 
* An important part of this project was also exploring block sparse LU factorisation and implementing a CPU version. The CPU version will be used as a baseline of the CPU offloaded version bit it is also a valuable implementation by itself.
* The CPU version is implemented in C. 
* When implementing this algorithm, we need a lot of bookkeeping for keeping track of the blocks. This we definitely want to reuse. 
* Therefore I found it very smart to keep my C implementation and then insert CUDA kernel calls the specific places where I want them.
* My implementation will be a hybrid CPU-GPU thing. 
 
### Data
* All the date of the matrix should be stored flattened. In my implementation I have stored the blocks column-wise and the elements in each block also column-wise. 
* The date could be moved to the device before doing any computations and then we LU factorise and then we move it back to the host.
  * We don't want to move data back and forth between the host and device 
  * What if we want to perform the dense LU factorisation on the diagonal blocks on the host?
  * What is more expensive - moving the diagonal block back and forth to compute on the host or computing it on the device? The GPU will probably not be fully utilised, depending on block sizes. However, I don't think this will be the bottleneck. 

### Three main kernels
* We have identified that there are three computational heavy parts of the algorithm. The backward and forward solves and the Schur's complement. 
* By offloading these three parts to the GPU, we expect to gain the greatest speed advantage. 

### The backward and forward solve kernels
* For these kernels, we want to update the relevant blocks by either backward or forward solve with the L or U from the diagonal.
* The kernels need to be work efficient, so that we only perform work on non-zero blocks of the matrix. My data structure will handle this as the non-zero blocks literally do not exist in the structure. 
* Each block in L21/U12 is independent of the other blocks in L21/U12. This means that we can perform the backward/forward solve in parallel and ideally we want to do this. 
* To begin with, an idea could be to perform the computation on one block at a time.
* It is valuable to do it in steps, as I can keep the control of the implementation more easily and also to be able to compare improvements along the way. 

### The Schur's complement kernel(s)
* My initial thought is that computing the Schur's complement will be the bottleneck. We have to multiply the same amount of blocks with each other as we went through in the L21 and U12 kernels.
* There are two situations that can happen when computing S. The regular Schur's update and the handling of fill-ins. Perhaps we should divide this in two kernels as they will behave quite differently. 
* But first of all, let's think about how we multiply N x N rectangular matrices

### Multiplying N x N rectangular matrices
* We need the kernel to be work efficient, meaning that we only compute the blocks of S that actually exists. I am pretty confident that my data structure handles this
* Each matrix-matrix multiplication does not depend on the others, so we can massively compute them in parallel
* Memory things we have to consider 
  * How much will the temporary memory of multiplying the matrices fill?
  * An idea could be to block it and reuse the memory
  * We could make a parameter for the block-size (not the matrix blocks, but blocks on GPU) perhaps depending on the dimensions of the matrices. But it might also be more flexible to not depend on the dimensions of the matrix blocks. 
* An idea for getting started with this task, could be to reference the blocks without flattening. Then we will need 1-2 loops to run through the data. This is not ideal, but might be an idea to get started. 
* This is more of a general problem, so someone might have done it before. Look into that!

### Handling fill-ins
* I do not want to handle the fill-ins on the GPU. 
* In the end, we will end up with a dense matrix. Where do we want to store this?

### Thoughts about memory
* To begin with we can keep everything in global memory. Then we can have a look at if we use anything multiple times and potentially move it to shared memory.
* Ideally we want coalesced memory, but that is an issue for later. 
* Where do we want to save the result? Stay in global or move to shared?

### Advantages about my data for the GPU
* I have access to the full data to begin with. 
* The structure does not change. 
* This means we don't have to allocate anything during the computation. Which is very good. 

### Big blocks and small blocks batched


