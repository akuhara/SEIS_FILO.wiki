# Parameter File

All programs in the SEIS_FILO package reads parameters from an ASCII format file. Parameter names used by these programs are common and can be checked in [the parameter list here](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List). The file name must be passed to the programs as the first command-line argument.  

__EXAMPLE__

```
recv_func_fwd [path to parameter file]
disper_fwd [path to parameter file]
mpirun -np 20 joint_inv [path to parameter file]
```

## Format
* Specify one parameter per line
* Parameter's name should be on the left side of "=" and the value on the right side
* Comment out by "#"
* Order insensitive
* Empty lines are just ignored
```
# Example
n_iter = 100000
n_chain = 20
```

## Required parameters for disper_fwd

* [fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin)
* fmax
* df
* cmin
* cmax
* dc
* disper_phase
* n_mode
* vmod_in
* disper_out

 













 