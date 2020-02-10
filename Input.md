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
|n_iter|integer|500000|Total iteration number, including burn-in period|
|n_burn|integer|250000|Iteration number for burn-in period|
|n_corr|integer|100|Interval of iterations at which the sampled model is saved|
|temp_high|double precision|30.0|Maximum temperature allowed for parallel tempering|
|n_chain|integer|5|Number of MCMC chains per one process|
|n_cool|integer|1|Number of non-tempered MCMC chains per one process|
|i_seed1|integer|11111111|Random seed 1 (Total of 4 random seeds are used to generate pseudo-random numbers by Xorshift algorithm)|
|i_seed2|integer|22222222|Random seed 2 (Total of 4 random seeds are used to generate pseudo-random numbers by Xorshift algorithm)|
|i_seed3|integer|33333333|Random seed 3 (Total of 4 random seeds are used to generate pseudo-random numbers by Xorshift algorithm)|
|i_seed4|integer|44444444|Random seed 4 (Total of 4 random seeds are used to generate pseudo-random numbers by Xorshift algorithm)|

### Parameters defining model space
|Parameter's name|Type|Default value|Description|
|:---|:---|:---|:---|
|k_min|integer|1|Minimum number of layers (excluding seawater and bottom half-space)|
|k_max|integer|21|Maximum number of layers (excluding seawater and bottom half-space)| 
|slove_vp|logical|F|T: solve for Vp, F: Vp is scaled to Vs|
|vp_min|double precision|4.5|Minimum P-wave velocity (km/s)|
|vp_max|double precision|9.0|Maximum P-wave velocity (km/s)|
|vs_min|double precision|2.5|Minimum S-wave velocity (km/s)|
|vs_max|double precision|5.0|Maximum S-wave velocity (km/s)|












 