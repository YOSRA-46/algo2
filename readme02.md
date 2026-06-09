This project implements an algorithm that determines whether two vectors are orthogonal using the dot product method. The program processes multiple pairs of vectors and evaluates each pair independently.

The algorithm first reads the number of vector pairs to be tested. For each pair, it reads the size of the vectors n, then stores the elements of the first vector v1 and the second vector v2 in arrays of integers. After that, it calls a procedure named dot_product, which computes the scalar product of the two vectors and stores the result in the variable ps.

Once the dot product is calculated, the algorithm checks its value. If the result is equal to zero, the two vectors are considered orthogonal and the algorithm prints “Orthogonal”. Otherwise, it prints “Not Orthogonal”.

This process is repeated for all given pairs of vectors. The algorithm uses arrays to represent vectors and a loop structure to handle multiple test cases efficiently.
