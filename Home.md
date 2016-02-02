Welcome to the BayesBinMix wiki!

# Basic usage:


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


# Required R packages

[`label.switching`](https://cran.r-project.org/web/packages/label.switching/index.html)