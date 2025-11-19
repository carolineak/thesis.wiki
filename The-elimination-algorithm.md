LU factorisation can be performed in many ways and there does not exist only a unique L and U for each matrix A. This is why it is an interesting topic to work on. 

A common problem of the classic blocks sparse LU factorisation, is the occurrence of fill-ins, that will result in an L and U that might not be as sparse as the original A. 

The article "Compress and eliminate..." by Sushnikova and Oseledets, proposes a way of handling these fill-ins by compressing and eliminating them. This project has drawn inspiration from their idea of eliminating, while compressing will be left as future work. 

This project will center around the algorithm, which I will from now on refer to as the elimination algorithm. Building upon Sushnikova and Oseledets work, this project will expand upon details of the algorithm and examine different choices that could be made - both from a point of just curiosity but also a point of eventually implementing on GPU. 