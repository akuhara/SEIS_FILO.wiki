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
# Snippet of the parameter file
n_iter = 100000
n_chain = 20
# The following lines give the same results.
n_burn = 50000
n_ bu rn= 500 0 0
```

 ## Required parameters for _disper_fwd_

* [fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin)
* [fmax](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmax)
* [df](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#df)
* [cmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#cmin)
* [cmax](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#cmax)
* [dc](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dc)
* [disper_phase](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#disper_phase)
* [n_mode](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_mode)
* [vmod_in](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vmod_in)
* [disper_out](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#disper_out)

## Required parameters for _recv_func_fwd_

* [n_smp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_smp)
* [delta](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#delta)
* [rayp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#rayp)
* [a_gauss](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#a_gauss)
* [t_pre](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#t_pre)
* [rf_phase](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#rf_phase)
* [deconv_flag](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#deconv_flag)
* [correct_amp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#correct_amp)
* [vmod_in](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vmod_in)
* [recv_func_out](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#recv_func_out)

## Required parameters for _joint_inv_

* [n_iter](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_iter)
* [n_burn](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_burn)
* [n_corr](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_corr)
* [n_chain](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_chain)
* [n_cool](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_cool)
* [temp_high](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#temp_high)
* [is_ocean](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#is_ocean)
* [ocean_thick](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#ocean_thick) (only required when is_ocean=T)
* [k_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#k_min)
* [k_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#k_max)
* [z_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#k_min)
* [z_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#k_max)
* [solve_vp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#solve_vp)
* [vp_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vp_min) (only required when solve_vp=T)
* [vp_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vp_max) (only required when solve_vp=T)
* [vs_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vs_min)
* [vs_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vs_max)
* [dev_z](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_z)
* [dev_vp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_vp) (only required when solve_vp=T)
* [dev_vs](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_vs)
* [n_bin_z](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_bin_z)
* [n_bin_vp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_bin_vp) (only required when solve_vp=T)
* [n_bin_vs](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_bin_vs)
* [i_seed1](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#i_seed1)
* [i_seed2](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#i_seed2)
* [i_seed3](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#i_seed3)
* [i_seed4](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#i_seed4)









 