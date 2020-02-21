# Parameter File for joint_inv

The inversion program, `joint_inv`, read parameters from an ASCII-format parameter file. The path to the parameter file must be given as the first command-line argument:

`mpirun -np 20 SEIS_FILO/bin/joint_inv [path to parameter file]`.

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

## 
 
 













 