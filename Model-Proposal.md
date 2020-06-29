At each iteration, a trial model is proposed by perturbing the current model. One of the six types of proposals listed below is randomly selected. 
* Brith proposal: add a layer
* Death proposal: delete a layer
* Depth proposal: perturb a layer bottom depth
* Vs proposal: perturb Vs of a layer
* Vp proposal: perturb Vp of a layer
* Sigma proposal: perturb data noise standard deviation of a dataset

## Tuning parameters

The amount of the perturbations is adjustable via tuning parameters, except for the birth and death proposals. 

|Proposal type|Tuning parameter|
|:---|:---|
|Depth proposal |[dev_z](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_z) |
|Vs prlposal|[dev_vs](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_vs)|
|Vp prlposal|[dev_vp](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_vp)| 
|Sigma prlposal|[dev_sig_rf](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_sig_rf), [dev_sig_c](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_sig_c), [dev_sig_u](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_sig_u)|
