## Characteristics
Here I will write some definition of the data from TICRA... later.

## Data on binary format
I will receive the data in a binary format (a .bin file).  
The file contains one array containing [num_blocks, row_start, row_stop, col_start, col_stop, values] with the types and dimensions [1 x Int32, num_blocks x Int32, num_blocks x Int32, num_blocks x Int32, num_blocks x Int32, ? x complex_32].   

The data is loaded into C and parsed as a block sparse format matrix. 