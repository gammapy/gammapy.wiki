Discussion with @lgreaux

## Uses cases

- In general, allow for vectorized sampler evaluation for performances
- More specific analysis examples:
   - nuisances parameter treatment
   - extension of EBL studies to DL3/4 following e.g. Greaux et al (2024). Hence mostly 1D analysis for now.
   - perform prior/posterior predictive checks (esp on 1D datasets)

## Requirements

- Keep current user interface
- Introduce an evolutive design with e.g. registries for `MapEvaluator`-like objects


## Ideas

Currently, neither FitStatistic objects nor MapEvaluator support vectorized evaluation. The parent model is updated internally for each set of parameters.
SpectralModel evaluation has been extended to support vectorized evluation for a sample of parameter values.The same should be done for the two additional layers.

With the addition of FitStatistic, we introduced a registry for the stat functions. The same thing could be done for MapEvaluators.

- 1D evaluation seems a plausible target for now. Don't try to build a geometry agnostic abstraction.

## Questions

- How to handle parameter vector wrt bound or frozen parameters?
- Do we still need the specific SamplerLikelihood class?
- How to perform parameter attribution to model.evaluate calls? Can we have Parameter objects containing vector of values?Or a mapping between Parameters and arrays of values?


## Example

### Example 1D MapEvaluator

```

``` 
