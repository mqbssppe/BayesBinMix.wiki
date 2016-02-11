Welcome to the BayesBinMix wiki!

# Main functions

1. `allocationSamplerBinMix` applies the allocation sampler augmented with the Metropolis-Hastings proposals of Nobile and Fearnside (2007).
2. `coupledMetropolis` applies a parallel Metropolis coupled MCMC algorithm. In this case parallel chains are run and the first one corresponds to the actual posterior distribution, while the rest of them are heated versions.  


# Basic usage:

## Allocation MCMC Sampler

    allocationSamplerBinMix( Kmax , alpha , beta , gamma , m , burn, data , thinning , ClusterPrior , ejectionAlpha , outputDir )

input:
* `Kmax`: maximum number of mixture components (integer)
* `alpha`: first shape parameter of the Beta prior distribution (positive)
* `beta`: second shape parameter of the Beta prior distribution (positive)
* `gamma`: a `Kmax`-dimensional vector containing the parameters of the Dirichlet prior distribution, e.g: `gamma = rep(1, Kmax)`
* `m`: number of MCMC iterations
* `burn`: burn-in period
* `thinning`: save every `thinning`-th MCMC iteration
* `ClusterPrior`: prior distribution of the number of components, either `'uniform'` or `'poisson'`
* `ejectionAlpha`: parameter which controls the Beta proposal of the ejection/absorption move (between 0 and 1, suggestion: 0.2)
* `outputDir`: output directory

## Parallel Metropolis coupled MCMC

    coupledMetropolis(Kmax, nChains, binaryData, outPrefix, ClusterPrior, m, heats)

* `nChains`: corresponds to the number of parallel chains and it should be no larger than the number of available cores (at least two but a value between 4 and 8 is recommended). 
* `heats`: should be a vector with `nChains` entries with `heats[1] = 1` and `heats[j]` for `j=2,...,nChains` between 0 and 1, e.g.: `nChains = seq(1,0.3,length = nChains)`. Some tuning may be necessary for achieving reasonable acceptance rates.

Note: in both cases the MCMC sample is post-processed automatically using the `label.switching` package.

For both functions more advanced options are available...

# Required R packages

1. [`label.switching`](https://cran.r-project.org/web/packages/label.switching/index.html)
2. [`foreach`](https://cran.r-project.org/web/packages/foreach/index.html)
3. [`doMC`](https://cran.r-project.org/web/packages/doMC/index.html)

