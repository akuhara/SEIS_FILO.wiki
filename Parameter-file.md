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
|z_min| double precision|0.0|Minimum layer interface depth beneath the sea level (km)|
|z_max| double precision|70.0|Maximum layer interface depth beneath the sea level (km)|
|solve_vp|logical|F|T: solve for Vp, F: Vp is scaled to Vs|
|vp_min|double precision|4.5|Minimum Vp (km/s)|
|vp_max|double precision|9.0|Maximum Vp (km/s)|
|vs_min|double precision|2.5|Minimum Vs (km/s)|
|vs_max|double precision|5.0|Maximum Vs (km/s)|
|n_bin_z|integer|50|Number of depth bins to construct posterior probability|
|n_bin_vp|integer|50|Number of Vp bins to construct posterior probability|
|n_bin_vs|integer|50|Number of Vs bins to construct posterior probability|
 
### Parameters for ocean layer
|Parameter's name|Type|Default value|Description|
|:---|:---|:---|:---|
|is_ocean|logical|F|T: Top layer is ocean and station on the ocean-bottom, F: No ocean layer|
|ocean_thick|double precision|0.0|Thickness of the ocean layer (km)|

### Parameters for random perturbations
|Parameter's name|Type|Default value|Description|
|:---|:---|:---|:---|
|dev_z|double precision|0.1|Standard deviation for random perturbation added to layer interface (km)| 
|dev_vp|double precision|0.04|Standard deviation for random perturbation added to Vp (km/s)|
|dev_vs|double precision|0.02|Standard deviation for random perturbation added to Vs (km/s)|

### Parameters for receiver functions
|Parameter's name|Type|Default value|Description|
|:---|:---|:---|:---|
|n_smp|integer|None|Number of elements for receiver functions|
|delta|double precision|None| Sampling interval for receiver functions (s)| 
|rayp|double precision|None| Ray parameter (s/km)|
|a_gauss|double precision|None|Gaussian low-pass filter parameter|
|t_pre|double precision|None|Time length preceding the direct P arrival on receiver functions (s)|
|phase|character(len=1)|None|Phase type (P or S)|
|deconv_flag|logical|None|Synthetic radial-component receiver functions are calculated T: WITH deconvolution by vertical component, F: WITHOUT deconvolution|
|correct_amp|logical|None|T: Compensate for energy loss by Gaussian low-pass filter, F: Do not compensate for it|
 













 