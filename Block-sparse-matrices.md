The backbone of my implementation is the data structure I choose to store my block sparse matrix as. The structure will both define how efficiently I store my data, but also how easy it is for me to navigate this data when performing computations - specifically an LU factorisation, where if I make my structure in a smart way, I can save myself a lot of trouble with complicated bookkeeping. 

Therefore this was the first task of the project and I would like to share some of the thoughts that went into the process of creating the data structure I ended up with. 

This project focuses on a subset of matrices that stem from real-life objects, for which the following properties hold. First, I took this into account and thought about what information I would for factorising.

### The structure of the block matrices
1. The block matrix is square
3. All blocks in the same block row slice has the same number of local rows and all the blocks in the same block column slice has the same number of local columns. This means that the diagonal blocks will always be square - but the non-diagonal blocks can be rectangular. 
4. The block structure is symmetric
5. The matrix itself is not symmetric 

### What properties does our data structure need in order to perform a block LU factorisation (without fill-ins for now)?
1. Find and access diagonal blocks (A_11)
2. Access blocks on the same row/column as the current diagonal block (A_21 and A_12)
3. Access blocks that intersect the blocks on the same row/column as the current diagonal block (A_22)  
4. Information about the size of the blocks

With access, I mean that we must be able to identify the correct block in the block matrix by e.g. a block index, and then find the data of the dense matrix stored in that block. 

If all the data was stored flattened, we would need the size of each block and the block index offset to find the data of the correct matrix.
Since we know blocks in the same row, will have the same number of rows and same principle for columns, we don't have to save the size for each block. Instead we could look-up the sizes of a specific block slice.   

A great priority for now is the easy access to the blocks. Because the storage of each block will be the heavy weight, it will be fine to store a couple of extra integers per block. 
 
### Column-major vs. row-major
In fortran, arrays are stored column-major. BLAS and LAPACK also assumes column-major storage. Also CUBLAS. In C, arrays are stored row-major but I think it will still be nice to force the column-major format on them, because we will be using BLAS routines. 

### Block CSC format
A idea for how to represent the block sparse matrices, could be the block CSC format.  
We then store:     
`block_values`: list of dense blocks, each of size b × b  
`block_row_indices`: row index of each block (in block units)  
`block_col_ptr`: index in `block_values` where each block column starts  

However, it would be nice to have easier access to the blocks with a dedicated block index used for lookup. As mentioned earlier, we do not need to keep the data structure to a bare minimum, since the storage of the blocks will take up the most computational space. 

Therefore, we could kind of combine the CSC and CSR format to be able to look-up blocks in both directions. 

***
## The current implemented block sparse format (3/10)
This is how the block sparse format looks right now - see code block below. Let me explain my thoughts about some of the features:
* **The data in the dense matrix block:** Right now it is stored as a pointer. In the future, when doing this on the GPU, we might want to access the data directly via indexing instead. 
* **The slices:** This provides me with easier access to blocks in the same row or column. This is relevant when looking for blocks in i.e. $A_{12}$ that we shall use for the block LU. This way we can just run trough the relevant row slice and find the existing blocks. It also provides easy access, when updating the Schur's complement. Let's say we must update block (2,3). Then we can look trough row_slice(2) and col_slice(3) to find the relevant blocks for the computation. I am not saying that this is the only way of accessing the blocks in the scenarios described, but it is definitely an "easy" way. 
* **The ranges:** The ranges provide knowledge about the global row/col indices of a block, which is very useful when e.g. multiplying a block sparse matrix with a dense vector. Each slice must contain there own range, since the sizes might differ from row to row and col to col. However, we do not need to store the range for each block, since all rows will have the same height and all columns will have the same width. 
* **The indices:** Each block will have a personal index to easily access them. 
* **The pivot vector:** When performing the LU factorisation of the diagonal blocks, we need to store a pivot vector. Since, we only need a pivot vector for each diagonal, we can store these in one global pivot vector, that we can then index into when needed. It is important to note that the pivot vector is not pivot vector for the full matrix, but ranges of it will be a pivot vector for that same range of the diagonal of the block matrix. 

```
// Dense matrix block
typedef struct {
    size_t rows;    // Number of rows
    size_t cols;    // Number of cols
    float complex *data;    // Size = rows*cols, column-major
    // NOTE: right now the struct itself doesn’t own the storage for the matrix data — it just has a pointer
} matrix_block;

// Integer range
typedef struct {
    int start;
    int end;
} int_range;

// Slice of blocks in a row/col
typedef struct {
    int num_blocks;     // Number of blocks in slice
    int *indices;       // Block indices
    int_range range;    // Index range on the slice
} block_slice;

// Block sparse matrix
typedef struct {
    int m, n;               // Global size of block matrix
    matrix_block *blocks;   // All blocks in matrix

    int num_blocks;         // Number of blocks

    int num_rows;           // Number of block-rows
    int num_cols;           // Number of block-cols

    block_slice *rows;      // Row slices
    block_slice *cols;      // Col slices

    int *row_indices;       // Row indices of the blocks
    int *col_indices;       // Column indices of the blocks

    int *global_pivot;      // Global pivot vector for all diagonal blocks
} block_sparse_format;
```

***
## The data structure on the GPU (27/10)
From the original data structure we keep the indices book keeping, because this is very useful when identifying the correct blocks in the LU factorisation. This bookkeeping will stay on the CPU. 
The data that goes on the GPU is the data of the blocks themselves. We want this data to be flattened, so we can index into it (with the threads). Therefore we have gotten rid of the pointer-based structure of the `matrix_block`. Instead lets highlight
* `flat_data`: Here all the elements of the blocks are stored flattened, column-wise both by block and by element
* `block_sizes` and `offsets`: These two arrays have length the same as the number of blocks. In `block_sizes`, the size of each block based on the lengths of the ranges of the current column slice and row slice, which that block belongs to, is stored. `offsets` is just an array after a scan is performed of the block size array, accumulating the offsets of each block into the flat data. 
* `relies_on_fillin` and `global_pivot`: These are only relevant after LU and I would prefer to move them to keep the data structure clean.
* `rows` and `cols`: Same book keeping as original CPU version. 
```
// Slice of blocks in a row/col
typedef struct {
    int num_blocks;     // Number of blocks in slice
    int *indices;       // Block indices
    int_range range;    // Index range on the slice
} block_slice;

// Block sparse matrix
typedef struct {
    int m, n;                   // Global size of block matrix
    int num_blocks;             // Number of blocks

    int num_rows;               // Number of block-rows
    int num_cols;               // Number of block-cols

    block_slice *rows;          // Row slices
    block_slice *cols;          // Col slices

    int *row_indices;           // Row indices of the blocks, len=num_blocks
    int *col_indices;           // Column indices of the blocks, len=num_blocks

    float complex *flat_data;   // All matrix blocks flattened, len=sum of all matrix block sizes

    int *block_sizes;           // Size of each block, len=num_blocks
    int *offsets;               // Offsets into flattened matrix blocks (offsets(block(i)) = acc(block_sizes(i-1))), len=num_blocks
    
    int *relies_on_fillin;      // Flag array to check if block relies of fill-in, len=num_blocks
    int *global_pivot;          // Global pivot vector for all diagonal blocks, len=sum of row range of each block
} block_sparse_format;  
```