# Observation Summary File

The observation summary file passes information of observed data to the inversion program `joint_inv`. 

## Surface wave dispersion curves

__Format__
* Comment out by # is acceptable
* Empty lines are ignored.
* Line 1: [n_disp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_disp) (The number of observed data files)
* Line 2 and after: Subset for each observed file summary (must be repeated n_disp times)
    * Line i: observed data filename
    * Line ii: [disper_phase](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#disper_phase), [n_mode](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_mode)
    * Line iii: [nf](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#nf), [fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin), [df](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#df)
    * Line iv: [cmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#cmin), [cmax](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#cmax), [dc](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dc)

 



## Receiver functions