When fill-ins occur, we move the fill-in and the blocks that will rely on the data in this fill-in to a dense matrix A_d. 
No problem, but when fill-ins do not occur in consecutive rows/cols, we must perform the Schur's complement update backwards if blocks in L_21 and U_12 exists that will lead to a Schur's complement in one of the blocks moved to A_d. 

