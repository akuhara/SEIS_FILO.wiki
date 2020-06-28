At each iteration, a trial model is proposed by perturbing the current model. We allow six types of proposals listed below.
* Brith proposal: add a layer
* Death proposal: delete a layer
* Depth proposal: perturb a layer bottom depth
* Vs proposal: perturb Vs of a layer
* Vp proposal: perturb Vp of a layer
* Sigma proposal: perturb data noise standard deviation of a dataset

Each of these proposal types is selected with an equal probability.
