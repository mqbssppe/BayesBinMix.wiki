Welcome to the BayesBinMix wiki!

This algorithm is used to estimate mixture of multivariate Bernoulli distributions. The main algorithm corresponds to the allocation sampler augmented with the Metropolis-Hastings proposals of Nobile and Fearnside (2007). In addition, parallel chains are run and the first one corresponds to the actual posterior distribution, while the rest of them are heated versions.  


# Basic usage:


    coupledMetropolis(Kmax, nChains, binaryData, outPrefix, ClusterPrior, m, heats, outPrefix )

* `nChains`: corresponds to the number of parallel chains and it should be no larger than the number of available cores (at least two but a value between 4 and 8 is recommended). 
* `heats`: should be a vector with `nChains` entries with `heats[1] = 1` and `0 < heats[j] < 1` for `j=2,...,nChains`, e.g.: `heats = seq(1,0.3,length = nChains)`. Some tuning may be necessary for achieving reasonable acceptance rates.
* `m`: denotes the number of MCMC cycles. Each MCMC cycle consists of 10 MCMC iterations. So a value of `m = 1000` to the `coupledMetropolis` sampler is "equivalent" to 10000 iterations of the `allocationSamplerBinMix` with `thinning = 10`.
* `Kmax`: maximum number of mixture components (integer)
* `outPrefix`: output directory


## More advanced options


* `alpha`: first shape parameter of the Beta prior distribution (positive). Default value: `alpha = 1`.
* `beta`: second shape parameter of the Beta prior distribution (positive). Default value: `beta = 1`.
* `gamma`: a `Kmax`-dimensional vector containing the parameters of the Dirichlet prior distribution. Default value: `gamma = rep(1, Kmax)`.
* `ClusterPrior`: prior distribution of the number of components, either `'uniform'` or `'poisson'`. Default: poisson.
* `ejectionAlpha`: parameter which controls the Beta proposal of the ejection/absorption move (between 0 and 1). Default value: 0.2.


Note: in the MCMC sample is post-processed automatically using the `label.switching` package.

For both functions more advanced options are available...

# Required R packages

1. [`label.switching`](https://cran.r-project.org/web/packages/label.switching/index.html)
2. [`foreach`](https://cran.r-project.org/web/packages/foreach/index.html)
3. [`doMC`](https://cran.r-project.org/web/packages/doMC/index.html)

