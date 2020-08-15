A program `joint_inv` performs transdimensional inversion of receiver functions and surface wave dispersion curves.

## Problem setting

The inveresion aims to constrain parameters regarding 1-D seismic velocity structure beneath a reciever. The model parameters are the number of layers, interface depths, and S- (and P-, if needed) wave velocity of each layer. Note that the number of model parameters is undecided a priori. A reversible-jump Markov-chain Monte Carlo (RJMCMC) can hendle this so-called transdimensional problem, which automatically selects the number of unknowns consistent with the complexity of input data. 

The program is designed to allow users to input any number of data in any combination of different data types. Involving many inputs, however, often results in the difficulty in choosing appropriate weights for each data. To overcome this, hierarchical Bayesian method is adopted where standard deviation of data noise is treated as unknown parameter. 

## Inversion scheme 




