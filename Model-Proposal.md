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
|Vs|[dev_vs](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#dev_vs) 
