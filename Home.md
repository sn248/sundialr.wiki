# Welcome to the Rcppsbmod wiki!

To run the inbuilt example of `cvRoberts_dns.c` taken from Sundials, run the following command:

`Rcppcvode(0.0, c(1,0,0), c(0,0,0), 1e-04, c(1e-4,1e-4,1e-4))`

This will take the already set values for Initial Conditions `y`, Initial value of first derivative `ydot`, relative error and absolute error (this has to be a vector with same length as `y`)
