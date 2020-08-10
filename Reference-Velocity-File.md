When solving for velocity anomalies ([solve_anomaly](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#solve_anomaly) = T), you must pass a reference velocity model through this file. The filename can be arbitrary but needs to be specified in a [main parameter file](https://github.com/akuhara/SEIS_FILO/wiki/Main-Parameter-File) using the parameter [solve_anomaly](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#ref_vmod_in).

## Format
|1st column |2nd column |3rd column |
|:---|:---|:---|
|Depth (km) |Vp (km/s) |Vs (km/s) |

An example is [here](https://github.com/akuhara/SEIS_FILO/blob/master/sample/joint_inv/case_2_rec_func_with_ref_vmod/ref_vmod.in). 

## Note 
* Depth increments must be constant.
* 
* The part shallower than the seafloor is ignored. Instead, the inversion fixes the properties of the ocean layer at values of parameters [vp_ocean](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vp_ocean) and [vs_ocean](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vs_ocean). 

