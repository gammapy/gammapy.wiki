# Proposal for reorganising the tutorials, HowTos and recipes

This is a place to discuss how we should group and present our various learning materials. 
We can benefit from the organisation of other projects such as [Astropy](https://docs.astropy.org/) and [SunPy](https://docs.sunpy.org/), which have slightly different options. 
In general, the [Diátaxis framework](https://diataxis.fr/) provides a nice vocabulary of the intersection of the learning materials. 

## Current status

| Type | Number | Notes |
|---|---|---|
| Tutorials | ~50 | A mix of full analyses and short specific task notebooks |
| HowTo | 24 | Very task focused |
| Recipes | 7 | Not currently working and often written for Gammapy<v1.0 |

The documentation currently takes **20 minutes to build**. That is only possible because the tutorials were deliberately kept 'simple' and 'light', therefore limiting the run time but also what we can show.
This has become apparent in recent times because we often show simplified examples, which users then copy directly, which may not always be correct for their use case.


## Problems

1. **Tutorials are bundled in a single group but serve two purposes.** Some are full A-to-Z analyses but others show a specific task. Currently, users cannot tell which is which until they go into the notebook.
2. **Recipes don't work and are difficult to update.** User contributions were a great idea, but the project has evolved a lot since then. Most of these recipes are using Gammapy<v1.0.
3. **Build time limits what we can show.** Keeping the build short means avoiding realistic, heavier datasets.
4. **Unclear boundaries between each of the above materials.** It isn't obvious where new content should go.


## Proposal

We could try to align a bit with Diátaxis. Below I address the above points with proposals.

### 1. Split tutorials into two groups
It would be more intuitive to split the tutorials based on the already clear separation (as noted above). 
- Full analyses from A to Z which are intended to be followed in order (i.e. [1D spectral analysis](https://docs.gammapy.org/2.1/tutorials/analysis-1d/spectral_analysis.html), [3D spectral analysis](https://docs.gammapy.org/2.1/tutorials/analysis-3d/analysis_3d.html))
- Smaller, self-contained notebooks focused on a singular thing which are intended for a specific task (i.e. [observational clustering](https://docs.gammapy.org/2.1/tutorials/details/observation_clustering.html), [theta square plots](https://docs.gammapy.org/2.1/tutorials/details/theta_square_plot.html))

- I can make an explicit list of both of these if needed

### 2. Retire the recipes

The 7 recipes can be either integrated into existing tutorials or removed:
- TSMapEstimator vs ExcessMapEstimator to be moved into the Estimator API
- Pulsar to be moved into Astrophysics Use Cases
- MCMC to be removed
- Interactively edit sky model to be removed
- Generate synthetic light curve to be add to Tutorials
- Dark matter to be removed (repeat of tutorials)
- Create background template to be updated and added to tutorials

2. Most of these recipes can just be integrated into the Gammapy tutorials or even removed as they are using Gammapy<v1.0


### 3. Build time limits

We could think of separating **quick tutorials built on every PR** from **heavier, more realistic ones built nightly/weekly/monthly or on release**


## What next?

Based on this, we should have a discussion of how to proceed. We could think about getting user input for this as well. I also thought of opening a PIG on this. 

- [ ] Figure out how to group the tutorials
- [ ] Decide the fate of the 7 recipes
- [ ] Prototype a new layout through a PIG
- [ ] Agree on the categories (i.e. tutorials, examples, howto) and where there should be hosted

Please provide any feedback in the discussion here.

Thanks!