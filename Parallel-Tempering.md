Parallel tempering is a technique offering more efficient MCMC sampling. Multiple MCMC samplings are performed in parallel, with each MCMC chain tempered by different temperatures. The temperatures control the performance of exploration in multidimensional space in the same manner as a popular simulated annealing method (_i.e._, The higher temperature is, the higher exploration ability). A vital element of this method is swapping temperatures between MCMC chains, which allows a non-tempered MCMC chain to make a big jump in multi-dimensional space. An excellent review of the parallel tempering technique is given by [Sambridge (2014)](https://doi.org/10.1093/gji/ggt342) in the context of geophysics.

## Related parameters
* [n_proc](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_proc)
* [n_chain](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_chain)
* [n_cool](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_cool)
* [temp_high](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#temp_high)
