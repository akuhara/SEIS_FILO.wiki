# Parameter List

The descriptions of parameters read by the SEIS_FILO's programs are given here. These parameters are supposed to be specified in the appropriate input files, which are different by programs and parameters. 

 ## Surface wave 

|Program|Where to specify|
|:---|:---|
|`disper_fwd`|parameter file (`disper_fwd.param`)|
|`recv_func_fwd`|N/A|
|`joint_inv`|observation summary file (`disper.obs`)|
### fmin
The minimum frequency of a dispersion curve (Hz).
* Type: Double precision

### fmax
The maximum frequency of a dispersion curve (Hz).
* Type: Double precision

### df
The frequency interval of a dispersion curve (Hz).
* Type: Double precision

### cmin
The minimum phase velocity (km/s). This value is used as the starting point of the root search for dispersion curves.
* Type: Double precision

### cmax
The maximum phase velocity (km/s).
* Type: Double precision

### dc
The phase velocity interval (km/s) used for the root search. This interval is used in the first-step rough search for zero crossings. The second-step binary search follows this rough search.
* Type: Double precision

### disp_phase
The phase-type of surface waves. L: Love-wave wave (not supported yet), R: Rayleigh wave.
* Type: Character (length=1)

### n_mode
The number of mode for surface waves. 0: fundamental mode, 1: 1st overtone, ...
* Type: Integer

### sig_c_min
The minimum standard deviation for data noise in phase velocity (km/s). Only used for inversion.
* Type: Double precision

### sig_c_max
The maximum standard deviation for data noise in phase velocity (km/s). Only used for inversion.
* Type: Double precision

### dev_sig_c
The standard deviation of random perturbation added to the standard deviation for data noise of phase velocity (km/s). Only used for inversion.
* Type: Double precision

### sig_u_min
The minimum standard deviation for data noise in group velocity (km/s). Only used for inversion.
* Type: Double precision

### sig_u_max
The maximum standard deviation for data noise in group velocity (km/s). Only used for inversion.
* Type: Double precision

### dev_sig_u
The standard deviation of random perturbation added to the standard deviation for data noise of group velocity (km/s). Only used for inversion.
* Type: Double precision

### disper_out
The output filename for _disper_fwd_.
* Type: Character (length=200)

## Receiver function
|Program|Where to specify|
|:---|:---|
|`disper_fwd`|N/A|
|`recv_func_fwd`|parameter file (`recv_func_fwd.param`)|
|`joint_inv`|observation summary file (`recv_func.obs`)|

### n_smp
The number of elements in receiver functions.
* Type: Integer

### delta
The sampling interval of receiver functions (sec).
* Type: Double precision

### rayp
Ray parameter (s*km^-1).
* Type: Double precision

### a_gauss
The parameter for the Gaussian low-pass filter.
* Type: Double precision

### t_pre
Time length (sec) preceding the direct P arrival on receiver functions.
* Type: Double precision

### rf_phase
The phase-type of receiver functions: P (P-wave); S (S-wave).
* Type: Characeter (length=1)

### deconv_flag
Whether the forward computation accompanies deconvolution (T) or not (F). For deconv_flag=T, receiver functions are computed by the deconvolution of the radial-component deconvolved by the vertical component. For deconv_flag=F, the output is the radial-component impulse response. 
* Type: Logical (T or F)

### correct_amp
Whether the observed receiver functions (input data) is corrected for the energy loss by the Gaussian low-pass filter.
See [here](https://github.com/akuhara/SEIS_FILO/wiki/Receiver-Function-Amplitude) for more details.
* Type: Logical (T or F)

### recv_func_out
The output SAC filename for _recv_func_fwd_.
* Type: Character (length=200)

### sig_rf_min
The minimum standard deviation for data noise for receiver function amplitude. Only used for inversion.
* Type: Double precision

### sig_rf_max
The maximum standard deviation for data noise for receiver function amplitude. Only used for inversion.
* Type: Double precision

### dev_sig_rf
The standard deviation of random perturbation added to the standard deviation for receiver function amplitude. Only used for inversion.
* Type: Double precision


## Forward computation

|Program|Where to specify|
|:---|:---|
|`disper_fwd`|parameter file (`disper_fwd.param`)|
|`recv_func_fwd`|parameter file (`recv_func_fwd.param`)|
|`joint_inv`|N/A|

## vmod_in

Input filename that contains a velocity model for the forward computation.
* Type: Character (length=200)

## MCMC
|Program|Where to specify|
|:---|:---|
|`disper_fwd`|N/A|
|`recv_func_fwd`|N/A|
|`joint_inv`|parameter file (`joint_inv.param`)|

### n_iter
The number of total iterations for the inversion, which includes the burn-in period.
* Type: Integer

### n_burn 
The number of iterations in the burn-in period. The sampled model is not saved for this period to forget the initial state. 
* Type: Integer

### n_corr
The interation interval at whith the sampled model is saved. This is useful to avoid artificial correlation to the previous sample. 
* Type: Integer

### n_proc
The number of processes. __NOTE:__ this parameter should be passed as command line arugment: `mpirun -np [n_proc] bin/joint_int joint_inv.in`, for example. ❌ DONOT put this parameter in any input files.
* Type: Integer

### n_chain
The number of MCMC chains per process.
* Type: Integer

### n_cool
The number of non-tempered MCMC chains per process.
* Type: Integer

### temp_high
The maximum temperature allowed for parallel tempering scheme. 
* Type: Double precision

### is_ocean
Whether the velocity strucure has the sea (T) or not(F).
* Type: Logical (T or F)

### ocean_thick
Thickness of the ocean layer (km)
* Type: Double precision 

### k_min
The minimum number of layers (excluding the seawater and bottom half-space).
* Type: Integer

### k_max
The maximum number of layer interfaces (excluding the seawater and bottom half-space).
* Type: Integer

### z_min
The minimum depth of layer interfaces (km below the sea surface). __NOTE:__ z_min must be deeper than the sea bottom for ocean setting.
* Type: Double precision

### z_max
The maximum depth of layer interfaces (km below the sea surface).
* Type: Double precision

### solve_vp
Whether Vp is solved for (T) or not (F).
* Type: Logical (T or F).

### vp_min
The minimum Vp (km/s)
* Type: Double precision

### vp_max
The maximum Vp (km/s)
* Type: Double precision

### vs_min
The minimum Vs (km/s)
* Type: Double precision

### vs_max
The maximum Vs (km/s)
* Type: Double precision

### vp_ocean
Vp of the ocean layer (km/s). The default value is 1.5 km/s.
* Type: Double precision

### rho_ocean
The density of the ocean layer (g/cm^3). The default value is 1.0 g/cm^3.
* Type: Double precision

### vp_bottom
Vp of the bottom half-space layer (km/s). The default value is 8.1 km/s. Set this parameter to be negative (and solve_vp to be .true.) if you want to solve for the Vp of this layer.
* Type: Double precision

### vs_bottom
Vs of the bottom half-space layer (km/s). The default value is 4.6 km/s. Set this parameter to be negative if you want to solve for the Vs of this layer.
* Type: Double precision

### rho_bottom
The density of the bottom half-space layer (km/s). The default value is 4.6 km/s. If a negative value is given to this parameter, the density of the bottom layer is determined empirically from its Vp.   
* Type: Double precision

### dev_z
The standard deviation of random perturbation added to layer interfaces (km)
* Type: Double precision

### dev_vp
The standard deviation of random perturbation added to P-wave velocity (km/s)
* Type: Double precision

### dev_vs
The standard deviation of random perturbation added to S-wave velocity (km/s)
* Type: Double precision

### n_bin_z
The number of depth bins to construct the posterior probability.
* Type: Integer

### n_bin_vp
The number of Vp bins to construct the posterior probability.
* Type: Integer

### n_bin_vs
The number of Vs bins to construct the posterior probability.
* Type: Integer

### disper_in
The filename of observation summary file for dispersion curves.
* Type: Character (length=200)

### recv_func_in
The filename of observation summary file for receiver functions.
* Type: Character (length=200)

### i_seed1
The number to initialize pseudo-random numbers. The Xorshift algorithm is used for the random number generation. 
* Type: Integer

### i_seed2
The number to initialize pseudo-random numbers. The Xorshift algorithm is used for the random number generation. 
* Type: Integer

### i_seed3
The number to initialize pseudo-random numbers. The Xorshift algorithm is used for the random number generation. 
* Type: Integer

### i_seed4
The number to initialize pseudo-random numbers. The Xorshift algorithm is used for the random number generation. 
* Type: Integer


