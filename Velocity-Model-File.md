# Velocity Model File

This file describes the velocity model that is passed to the forward computation programs (i.e., `disper_fwd` and `recv_func_fwd`).

## Format
* Line 1: the number of layer (including seawater and half-space).
* Line 2 and after: Vp (km/s),  Vs (km/s), density (g/cm^3), thickness (km)

__NOTE__
* For the ocean layer, set Vs to be lower than 0 (this is allowed only for the topmost layer).
* The thickness of the bottom layer (half-space) is not used.
* Comment out and empty lines are not allowed for this file

__EXAMPLE__
```
3
1.5 -1.0 1.0 2.0
5.0 2.4 2.8 7.0
8.1 4.6 3.3 999.0
```


  