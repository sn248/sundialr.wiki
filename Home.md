## Introduction
Ordinary Differential Equations (ODEs) describe the rate of change of dependent variables with respect to a single independent variable and are used in many fields to model behavior of the system. There are many good C libraries available to solve (i.e., integrate systems of ODEs) and [SUNDIALS](https://computation.llnl.gov/projects/sundials/sundials-software) available from the Lawrence Livermore National Laboratory is a one of the most popular and well-respected C library for solving non-stiff and stiff systems of ODEs.

_*Currently, this package provides an interface to the CVODE function (serial version) in the library which is used to solve ODEs (or Initial Value Problems). In future, I plan to provide interface for the other solvers in the library also. Right now, this package serves as a test case for providing an interface to the SUNDIALS library for R users.*_ 

_One of the advantage of using this package is that all the source code of the `SUNDIALS` library is bundled with the package itself, so it does not require the `SUNDIALS` library to be installed on the machine separately (which is sometimes not trivial for Windows)._

Also, since this package using `Rcpp` to bundle the C code, we can use the notation used in `Rcpp` to describe the system of ODEs. As an example, we try to solve the `cv_Roberts_dns.c` problem, the original code can be found [here](https://github.com/LLNL/sundials/blob/master/examples/cvode/serial/cvRoberts_dns.c).

As described in the link above,  the problem is from chemical kinetics, and consists of the following three rate equations:         

***

\\[
\begin{aligned}
\frac{dy_1}{dt} &= -.04 \times y_1 + 10^4 \times y_2 \times y_3  \\ 
\frac{dy_2}{dt} &= .04 \times y_1 - 10^4 \times y_2 \times y_3 - 3 \times 10^7  \times y_2^2 \\
\frac{dy_3}{dt} &= 3 \times 10^7 \times y_2^2 
\end{aligned}
\\]


on the interval from time `t = 0.0` to  `t = 4E10^{10}`, with initial conditions: 

`y_1  = 1.0 , y_2 = y_3 = 0`

**The problem is stiff.**

The original example , While integrating the system, also uses the rootfinding feature to find the points at which 

`y_1 = 1E10^{-4}` or at which `y_3 = 0.01`, 

but currently root-finding is not supported in this version. As, in the original example this package also solves the problem with the BDF method, Newton iteration with the SUNDENSE dense linear solver, however, without a user-supplied Jacobian routine. (unlike the original example). It uses a scalar relative tolerance and a vector absolute
tolerance (which can be provided as an input). Output is printed in decades from **t = 0.4** to ** t = 4E10^{10}**.

The system of equations can be expressed using `Rcpp`'s `NumericVector` as follows:

```c++
#include <Rcpp.h>
using namespace Rcpp;

// [[Rcpp::export]]
NumericVector cvRoberts_dns (double t, NumericVector y){

  // Initialize ydot filled with zeros
  NumericVector ydot(y.length());

  ydot[0] = -0.04 * y[0] + 1e04 * y[1] * y[2];
  ydot[2] = 3e07 * y[1] * y[1];
  ydot[1] = -ydot[0] - ydot[2];

  return ydot;

}
```
The above is a re-write of the `cvRoberts_dns` example in the documentation of `CVODE`. The original example can be found the document [here](https://computation.llnl.gov/sites/default/files/public/cv_examples.pdf).

A key step is to generate a pointer to the function defined above. This requires two sub-steps

- defining a type (`typedef`) for the function pointer
- using function address to return `XPtr` (which is an `Rcpp` version of `ExternalPointer` in `R`)

See the code below, make sure that the name after `&` sign *must match* the name of the function used to calculate `ydot` or rates of change. Although a little convoluted, defining the function using `C++` using `Rcpp` and accessing it using `XPtr` can lead to significant gain in performance, hence this approach is applied over defining the function in `R`.

```c++
typedef NumericVector (*funcPtr) (double t, NumericVector y);

// [[Rcpp::export]]
XPtr<funcPtr> putFunPtrInXPtr() {

        // variable after `&` below MUST MATCH function name
	XPtr<funcPtr> rhs_ptr(new funcPtr(&cvRoberts_dns), false); 
	return rhs_ptr;

}
```

Both `C++` code fragments should be combined in the same file. Finally, we need to call the `putFunPtrInXPtr()`
function from `R`. The entire file an `R` script file to create right hand side of ODE function (which calculates rates of change) is as follows:

```r
Rcpp::sourceCpp(code = '

#include <Rcpp.h>
using namespace Rcpp;

typedef NumericVector (*funcPtr) (double t, NumericVector y);

// [[Rcpp::export]]
NumericVector cv_Roberts_dns (double t, NumericVector y){

  // Initialize ydot filled with zeros
  NumericVector ydot(y.length());

  ydot[0] = -0.04 * y[0] + 1e04 * y[1] * y[2];
  ydot[2] = 3e07 * y[1] * y[1];
  ydot[1] = -ydot[0] - ydot[2];

  return ydot;

}

// [[Rcpp::export]]
XPtr<funcPtr> putFunPtrInXPtr() {

  XPtr<funcPtr> rhs_ptr(new funcPtr(&cv_Roberts_dns), false);
  return rhs_ptr;

}')


# R code to generate time vector, IC and solve the equations
time_t <- c(0.0, 0.4, 4, 40, 4E2, 4E3, 4E4, 4E5, 4E6, 4E7, 4E8, 4E9, 4E10)
my_fun <- putFunPtrInXPtr()
df <- cvode(time_t, c(1,0,0), my_fun , 1e-04, c(1e-8,1e-14,1e-6))
```
The result should be the following matrix in which first column is time and the second, third and fourth column are the values of `y1`, `y2` and `y3` respectively.

`> df`
       `[,1]         [,2]         [,3]         [,4]`
 `[1,] 0e+00 4.000000e+10 6.043000e-08 2.417200e-13`
 `[2,] 4e-01 9.851641e-01 3.386242e-05 1.480205e-02`
 `[3,] 4e+00 9.055097e-01 2.240338e-05 9.446793e-02`
 `[4,] 4e+01 7.158016e-01 9.185043e-06 2.841892e-01`
 `[5,] 4e+02 4.505209e-01 3.222826e-06 5.494759e-01`
 `[6,] 4e+03 1.832217e-01 8.943516e-07 8.167774e-01`
 `[7,] 4e+04 3.898091e-02 1.621669e-07 9.610189e-01`
 `[8,] 4e+05 4.936971e-03 1.984450e-08 9.950630e-01`
 `[9,] 4e+06 5.170103e-04 2.069098e-09 9.994830e-01`
`[10,] 4e+07 5.204927e-05 2.082078e-10 9.999480e-01`
`[11,] 4e+08 5.184946e-06 2.073989e-11 9.999948e-01`
`[12,] 4e+09 5.246212e-07 2.098486e-12 9.999995e-01`
`[13,] 4e+10 6.043000e-08 2.417200e-13 9.999999e-01`