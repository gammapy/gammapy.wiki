# Gammapy Open Statistics Questions

This is a loose collection of statistics questions and issues we discussed in the past among Gammapy developers and users:

- Allow for negative fluxes when modeling sources?
- Allow for negative fluxes when computing flux points? 
- Statistical bias in `wstat` when there are no "off" counts?
- Which null hypothesis to choose for compute upper limits? A physical boundary like flux=0? Or a negative flux if this turns out to be the best fit.
- How to incorporate systematics on background model in the analysis?
- How to incorporate systematics on instrument response functions in the analysis?
- How to account for systematics on e.g. energy estimates?
- Which TS difference to choose for computing a given error / upper limit confidence interval?
- Which effect on errors / ULs do hard parameter boundaries have? 
- How to combine likelihoods in a joint likelihood fit? The concept of "weighted" likelihoods in general...
- Spectral unfolding methods?
- Spatial unfolding methods?
- In general Gammapy has no API for Bayesian methods, but we plan to add it...