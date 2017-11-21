# Welcome to the Rcppsbmod wiki!

To run the inbuilt example of `cvRoberts_dns.c` taken from Sundials, run the following command:

`cvode(time_t, c(1,0,0), c(0,0,0), 1e-04, c(1e-4,1e-4,1e-4))`

Of course, first `time_t` needs to be defined. Here it is defined as `time_t <- c(0.0, 0.4, seq(from = 10.4, len = 12, by = 10))`

This will take the already set values for Initial Conditions `y`, Initial value of first derivative `ydot`, relative error and absolute error (this has to be a vector with the same length as `y`). Also, the time steps at which the solution will be output and the final time are in built (same as in the original code) and cannot be changed.

To run `cvode` with your own set of reactions, the first step is to define the set of reactions in a `.cpp` file (see an example of how to define the file at the end)

Run the command

`Rcpp::sourceCpp('test.cpp')`

where `test.cpp` is the name of the file which contains the ODEs. This should generate the following function in the workspace

`putFunPtrInXPtr()`

Now call this function as 

`my_fun <- putFunPtrInXPtr()`, where `my_fun` can be any name name, which will be input to the solver.

This can now be run as 

`cvode_str(time_t, c(1,0,0), my_fun , 1e-04, c(1e-4,1e-4,1e-4))`

The `test.cpp` is defined as follows

    #include <Rcpp.h>
    using namespace Rcpp;
    
    #include <cvode/cvode.h>               /* prototypes for CVODE fcts., consts. */
    #include <nvector/nvector_serial.h>    /* serial N_Vector types, fcts., macros */
    #include <cvode/cvode_dense.h>         /* prototype for CVDense */
    #include <sundials/sundials_dense.h>   /* definitions DlsMat DENSE_ELEM */
    #include <sundials/sundials_types.h>   /* definition of type realtype */
    
    static int MassBalances (realtype t, N_Vector y, N_Vector ydot, void *user_data){
    
    
      NV_Ith_S(ydot,0) = -0.04 * NV_Ith_S(y,0) + 1e04 * NV_Ith_S(y,1) * NV_Ith_S(y,2);
      NV_Ith_S(ydot,2) = 3e07 * NV_Ith_S(y,1) * NV_Ith_S(y,1);
      NV_Ith_S(ydot,1) = -NV_Ith_S(ydot,0) - NV_Ith_S(ydot,2);
    
    
      return(0);
    
    }
    
    typedef int (*funcPtr)(realtype t, N_Vector y, N_Vector ydot, void *user_data);
    
    // [[Rcpp::export]]
    XPtr<funcPtr> putFunPtrInXPtr() {
    
      // return(XPtr<funcPtr>(new funcPtr(&MassBalances)));
      // return(XPtr<funcPtr>(new funcPtr(&MassBalances)));
      XPtr<funcPtr> testptr(new funcPtr(&test), true);
      return testptr;
    
    }