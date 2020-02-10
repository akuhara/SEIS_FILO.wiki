# Parameter file
All programs in the SEIS-FILO package read parameters from an ASCII-format parameter file. The path to the parameter file must be given as the first command-line argument:

`mpirun -np 20 SEIS_FILO/bin/rayleigh_inv params.in`.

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

## Parameter list
### General parameters for MCMC
|Parameter's name|Type|Default value|Description|
|:---|:---|:---|:---|
|n_iter|double precision||Total iteration number|




 