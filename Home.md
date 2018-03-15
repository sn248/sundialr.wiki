# Welcome to the Rcppsbmod wiki!

To solve a system of ODE using the `cvode` function of this package, perform the following steps

1. Define the time vector at which solution is required, i.e.,  `time_t <- c(0.0, 0.4, seq(from = 10.4, len = 12, by = 10))`

2. To run `cvode` with your own set of reactions, the second step is to define the set of reactions in a `.cpp` file (see an example of how to define the file at the end)

Run the command

`Rcpp::sourceCpp('test.cpp')`

where `test.cpp` is the name of the file which contains the ODEs. This should generate the following function in the workspace

`putFunPtrInXPtr()`

Now call this function as 

`my_fun <- putFunPtrInXPtr()`, where `my_fun` can be any name name, which will be input to the solver. `my_fun` is an `external pointer` to the function `test`.

This can now be run as 

`cvode(time_t, c(1,0,0), my_fun , 1e-04, c(1e-4,1e-4,1e-4))`

Here `1e-04` is the relative error, and `c(1e-4,1e-4,1e-4)` is the absolute error. 

The `test.cpp` is defined as follows (note that this file also exports the function `putFunPtrInXPtr()` which generates a function pointer to the `test` function.

    #include <Rcpp.h>
    using namespace Rcpp;
    
    #include <cvode/cvode.h>               /* prototypes for CVODE fcts., consts. */
    #include <nvector/nvector_serial.h>    /* serial N_Vector types, fcts., macros */
    // #include <cvode/cvode_dense.h>         /* prototype for CVDense */
    // #include <sundials/sundials_dense.h>   /* definitions DlsMat DENSE_ELEM */
    // #include <sundials/sundials_types.h>   /* definition of type realtype */
    
    static int test (realtype t, N_Vector y, N_Vector ydot, void *user_data){
    
    
      NV_Ith_S(ydot,0) = -0.04 * NV_Ith_S(y,0) + 1e04 * NV_Ith_S(y,1) * NV_Ith_S(y,2);
      NV_Ith_S(ydot,2) = 3e07 * NV_Ith_S(y,1) * NV_Ith_S(y,1);
      NV_Ith_S(ydot,1) = -NV_Ith_S(ydot,0) - NV_Ith_S(ydot,2);
    
    
      return(0);
    
    }
    
    typedef int (*funcPtr)(realtype t, N_Vector y, N_Vector ydot, void *user_data);
    
    // [[Rcpp::export]]
    XPtr<funcPtr> putFunPtrInXPtr() {
    
      XPtr<funcPtr> testptr(new funcPtr(&test), true);
      return testptr;
    
    }