# Requirements

The following libraries must be installed. 

* [FFTW library](http://fftw.org/)
* [LAPACK library](http://www.netlib.org/lapack/)

The appropriate locations of the above libraries must be specified in `src/Makefile`. 

* [Open MPI](https://www.open-mpi.org/)

It is recommended to compile Open MPI with GNU Fortran compiler (_i.e._, `gfortran`). In that case, you can use Makefile without changing compiler options.

