This checkpoint implements an algorithm that takes two arrays A[0..n-1] and B[0..m-1] and calculates the sum of all distinct elements, meaning elements that appear in only one of the two arrays and not in both. 
The algorithm works by checking each element of array A against all elements of array B; if it is not found, it is added to the sum. The same process is repeated for elements of array B against array A.
 Finally, the total sum of all non-common elements is printed as the result.
  The time complexity of this approach is O(n × m), and it uses constant extra space.