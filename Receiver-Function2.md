
Radial and vertical components of synthetic seismograms are calculated using the Propagator Matrix method of Thomson and Haskell. In the case of offshore setting, we adopt a boundary condition that requires zero traction on the seafloor. Also, we use equations of acoustic wave propagation rather than imitating the acoustic waves by setting Vs ~ 0 on the equations of elastic waves. 

## Deconvolution
We have two options for deconvolution:

### Water-level deconvolution ([deconv_flag](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#deconv_flag) = T)
Radial component records are deconvolved by vertical component records using water-level deconvolution. The resulting receiver functions are compared with observed waveforms to measure misfits.

### No deconvolution ([deconv_flag](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#deconv_flag) = F)
No deconvolution is carried out. Synthetic radial component seismograms are directly compared with observed waveforms. You may choose this option if you have Green's function estimations instead of receiver functions (e.g., [Kumar et al. 2010](https://doi.org/10.1111/j.1365-246X.2009.04469.x); [Akuhara et al. 2019](https://doi.org/10.1029/2018JB016499)).  

## Filtering
A Gaussian low-pass filter is applied to the deconvolved seismograms: 

![codecogseqn](https://user-images.githubusercontent.com/31914302/53931636-677f7d00-40d9-11e9-8325-de8240db9c02.gif)

where _a_ is a tuning parameter (Use [a_gauss](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#a_gauss) to tune this parameter).  

## Normalization
See [this page](([deconv_flag](https://github.com/akuhara/SEIS_FILO/wiki/Receiver-Function-Amplitude)

## S receiver function
When computing for S wave incidence, resultant seismogram is subject to time and sign reversals, following the convention for S receiver functions. 
