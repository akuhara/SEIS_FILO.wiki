# Observed Data File

This page describes the formats of input files that contain observed data (surface wave dispersion curves and receiver functions) for the inversion analysis. Different formats are used for the two-type measurements. 

## Surface wave dispersion curves

__Format__

|1st col.|2nd col.|3rd col.|4th col.|
|:---|:---|:---|:---|
|Phase velocity (km/s)|Data availability (T or F)| Group velocity (km/s)|Data availability (T or F)|

* Ascending order is assumed in terms of frequency (the first line must contain measurements at [fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin)).
* Example is [here](https://github.com/akuhara/SEIS_FILO/blob/master/sample/joint_inv/rayleigh.0th).

## Receiver functions

* Use [SAC data file format](https://ds.iris.edu/files/sac-manual/manual/file_format.html). 