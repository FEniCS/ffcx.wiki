Plans for sum factorization in rank 0 and rank 1.

Before starting the work on sum factorization we need the following
structure, so then we can apply sum factorization to the appropiate stesp.

Step 1:
 - Compute and store coefficients at quadrature points.
 - Input: C pairs of coefficients + tabulated basis functions 
     - W_0[N0], W_1[N1], ... , W_C[NNw]
     - Phi_0[Nq][N0], Phi_1[Nq][N0], .., Phi_0[Nq][N0]
 - Output: M arrays of coefficient at quadrature points
     - w_0[Nq], w_1[Nq], ..., w_M[Nq]

Step 2:
 - Compute and store Jacobian for each quadtradutre point
 - Input: Cell coordinates, derivative basis function of coordinate map
 - Output: J[Nq][gdim][tdim]


Sept 3:
 - Scale and transform quadrature data using Jacobian.
 - Input: Jacobian and Coefficients at quadrature points.
     - J[Nq][gdim][tdim]
     - w_0[Nq], w_1[Nq], ..., w_M[Nq]
 - Output: Q coefficients at qudratture points, where Q is number of basis functions + the number of basis derivatives
           For example Poisson in 3d: fw0[Nq], fw1[Nq], fw2[Nq] for Dphi0, Dphi1, Dphi2 respectively.
           For mass action in 3d: fw0[Nq] for Phi0...
     - fw_0[Nq], fw_1[Nq], .., fw_Q[Nq]

Step 4:
  - Compute contributions to local tensor
  - Input: Q pairs of coefficients + basis functions.
    - fw_0[Nq], fw_1[Nq], .., fw_Q[Nq], Phi_0, Phi_1, Phi_Q
  - Output: Local tensor
    - A[Nd]
   

           



