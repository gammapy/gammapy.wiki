

## Proposed projects prioritization

### Important - urgent

- [Separation of internal data model and data formats](https://github.com/orgs/gammapy/projects/7)
  - Implement internal Observation table: 2.1
  - Implement EventList writer with validation of GADF. (important for SDC): 2.1 
- [Implementing Bayesian frameworks in GP](https://github.com/orgs/gammapy/projects/26)
  - Finish up documentation on existing features : 2.1
  - Implement additional functionalities e.g. 
     - [Bayesian Model selection](https://github.com/gammapy/gammapy/issues/6019): 2.1
     - [Add utilities to create arviz.InferenceData from SamplerResult](https://github.com/gammapy/gammapy/pull/6024)
- Sensitivity estimation
  - [Adapt SensitivityEstimator to support MapDataset and joint datasets](https://github.com/gammapy/gammapy/issues/4712): 2.1
  - [Generic sensitivity estimation](https://github.com/gammapy/gammapy/issues/4576)
  - [Task list for Sensitivity estimations](https://github.com/gammapy/gammapy/issues/5344): 2.1
- Metadata 
  - what is required for SAT release? New CTAO data/metadata format.
- [Visualisations](https://github.com/orgs/gammapy/projects/34)
  - Need to decide on Plotters PIG 

### Important - not so urgent

- Model refactoring
  - [PIG 29: A generalised sky model](https://github.com/gammapy/gammapy/pull/5668)
  - Refactor MapEvaluator - Create NPredModel
  - Adapt to array API and JAX: 
     - [Remove operations with quantity in gammapy.maps](https://github.com/gammapy/gammapy/pull/5278)
- Systematic uncertainty models
  - [[PIG] Systematics Modifier API](https://github.com/gammapy/gammapy/pull/5947)
- Penalties and priors
  - [A regularized flux points estimator](https://github.com/gammapy/gammapy/pull/5625)
  - [Addition of FitStatistic penalties](https://github.com/gammapy/gammapy/pull/5838)
- Geometry based fitting 
  - [Adding a forward folding estimator for estimating spectral profiles](https://github.com/gammapy/gammapy/issues/5732)
  - [ResolvedEstimator to fit models on datasets in bins defined by an axis.](https://github.com/gammapy/gammapy/pull/5444)
  - [Introduction of the FitResults container class for lists of FitResult objects and axes](https://github.com/gammapy/gammapy/pull/5443)
- Unbinned analysis:
  - [PIG 25 - Unbinned analysis](https://github.com/gammapy/gammapy/pull/4253)
  - [1st implementation of the `EventDataset`](https://github.com/gammapy/gammapy/pull/5677)
- [Dark Matter utilities](https://github.com/orgs/gammapy/projects/29)
  - Need to build a working group on this and follow up progress


## Subpackage cleanup and improvements

### High priority

### Low priority
- Map
...
