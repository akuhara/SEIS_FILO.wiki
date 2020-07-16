User can adjust lower and upper bounds of uniform prior probabilities via the parameters listed below.

|Model parameter | Lower bound|Upper bound|
|:---|:---|:---|
|# of layer|[k_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#k_min)| [k_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#k_max)|
|Layer bottom depth|[z_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#z_min)| [z_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#z_max)|
|Vs|[vs_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vs_min)| [vs_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vs_max)|
|Vp|[vp_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vp_min)| [vp_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#vp_max)|
|Standard deviation of receiver function noise|[sig_rf_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_rf_min)| [sig_rf_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_rf_max)|
|Standard deviation of phase velocity noise|[sig_c_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_c_min)| [sig_c_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_c_max)|
|Standard deviation of group velocity noise|[sig_u_min](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_u_min)| [sig_u_max](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_u_max)|

If [solve_anomaly](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#solve_anomaly) is true, Gaussian-type priors with zero-mean are assumed for the velocity anomalies. The standard deviation can be adjusted by the parameters below.

|Model parameter | Standard deviation (km/s) |
|:---|:---|
|Vp anomaly|[sig_dvp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_dvp) |
|Vs anomaly|[sig_dvs](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#sig_dvs) |
