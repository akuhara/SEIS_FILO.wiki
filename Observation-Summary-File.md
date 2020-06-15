# Observation Summary File

The observation summary file passes information of observed data to the inversion program `joint_inv`. Different file formats are used for surface wave dispersion curves and receiver functions. The filename can be arbitrary, which are to be specified in [the parameter file](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-File) via the parameters [disper_in](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#disper_in) and [recv_func_in](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#recv_func_in).

## Observation summary file for surface wave dispersion curves 

__Format__
* Comment out by # is acceptable
* Empty lines are ignored.
* Line 1: [n_disp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_disp) (The number of observed data files)
* Line 2 and after: Subset for each observed file summary (must be repeated n_disp times)
    * Line i: observed data filename
    * Line ii: [disper_phase](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#disper_phase), [n_mode](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_mode)
    * Line iii: [nf](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#nf), [fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin), [df](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#df)
    * Line iv: [cmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#cmin), [cmax](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#cmax), [dc](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dc)
    * Line v: [sig_c_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_c_min), [sig_c_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_c_max), [dev_sig_c](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_sig_c)
    * Line vi: [sig_u_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_u_min), [sig_u_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_u_max), [dev_sig_u](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_sig_u) 
* The example is [here](https://github.com/akuhara/SEIS_FILO/blob/master/sample/joint_inv/disper.in).

 

## Observation summary file for receiver functions

__Format__
* Comment out by # is acceptable
* Empty lines are ignored.
* Line 1: [n_rf](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_rf) (The number of observed data files)
* Line 2 and after: Subset for each observed file summary (must be repeated n_rf times)
    * Line i: observed data filename
    * Line ii: [a_gauss](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#a_gauss), [rayp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#rayp), [delta](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#delta)
    * Line iii: [rf_phase](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#rf_phase)
    * Line iv: t_start (start time of analysis window), t_end (end time of the analysis window)
    * Line v: [sig_rf_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_rf_min), [sig_rf_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_rf_max), [dev_sig_rf](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_sig_rf) 
    * Line vi: [deconv_flag](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#deconv_flag), [correct_amp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#correct_amp)
* The example is [here](https://github.com/akuhara/SEIS_FILO/blob/master/sample/joint_inv/recv_func.in).