# RV-Sparse  

# CSR Representation
There are 3 arrays: 'values' 'col_indices' 'row_ptrs' all are given as references in the function call

values: Has all non 0 values of the dense matrix in order
col_indices: Has the column idx of the value
row_ptrs: Has number of non 0 values in all the rows before this

# Multiplication

In CSR format we have the number of elements in a certain row. We can just go through each row in the CSR and multiply with the corrosponding row,col in x

# Optimization

Make the CSR arrays first its a simple loop just go through the dense matrix if the value is not 0 then add record to csr
We can parallelize or vectorized the multiplication quite easily since each operation only needs to write to its specific index the code written here uses OpenMP which might not support riscv but it works for this challenge 
