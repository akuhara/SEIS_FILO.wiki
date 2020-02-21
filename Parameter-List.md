# Parameter List
## Surface wave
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




