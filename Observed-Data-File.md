# Observed Data File

This page describes the formats of input files that contain observed data (surface wave dispersion curves and receiver functions) for the inversion analysis. Different formats are used for the two-type measurements. The filename should be passed to the program via the parameters [disper_in](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#diper_in) for the dispersion curves and [recv_func_in](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#recv_func_in) for receiver functions. 

## Surface wave dispersion curves

__Format__

|1st col.|2nd col.|3rd col.|4th col.|
|:---|:---|:---|:---|
|Phase velocity (km/s)|Phase velocity uncertainty (km/s)| Group velocity (km/s)|Group velocity uncertainty (km/s)|

* Each line contains phase velocity, phase velocity uncertainty, group velocity, and group velocity uncertainty of a certain frequency. 
* Acsending order is assumed in terms of frequency (the first line must contain measurements at [fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin)).
* Empty lines and comment out is not allowed. 
* If the measurements is not available at a certain frequency, set negative values for the corresponding uncertainty. 