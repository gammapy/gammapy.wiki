Here we list the major API changes that were introduced in v0.19. This list is meant to show how and help to migrate existing scripts/notebooks from v0.18.2 to the new release.

The changes are listed in categories following the data processing flow.

The dev version documentation is accessible here: 
https://docs.gammapy.org/dev/


# Table of Contents
- [Datastore and data handling](#datastore-and-data-handling)
  * [Filtering incomplete observations](#filtering-incomplete-observations)
- [Dataset creation and data reduction Makers](#dataset-creation-and-data-reduction-makers)
  * [Creating a Region object from a ds9 string](#creating-a-region-object-from-a-ds9-string)
  * [Creating a SpectrumDataset](#creating-a-spectrumdataset)
  * [Computing the 1D reduced IRFs for extended sources](#computing-the-1d-reduced-irfs-for-extended-sources)
  * [Building an exclusion mask](#building-an-exclusion-mask)
- [Datasets handling](#datasets-handling)
  * [Getting the energy range of a Dataset](#getting-the-energy-range-of-a-dataset)
- [Modeling and Fitting](#modeling-and-fitting)
  * [Creating and running a `Fit` object](#creating-and-running-a--fit--object)
  * [Working with compound spectral models](#working-with-compound-spectral-models)
- [Estimators and the FluxPoints API](#estimators-and-the-fluxpoints-api)
  * [Accessing different flux quantities](#accessing-different-flux-quantities)
  * [Plotting flux quantities](#plotting-flux-quantities)
    + [Flux points](#flux-points)
    + [Flux maps](#flux-maps)
  * [Accessing the flux points table](#accessing-the-flux-points-table)
  * [Creating FluxPoints from a Table](#creating-FluxPoints-from-a-Table)
  * [Stacking flux points / unique energy definition](#stacking-flux-points-/-unique-energy-definition)
  * [Changing upper limits threshold](#changing-upper-limits-threshold)
  * [Working with lightcurves](#working-with-lightcurves)
  * [Working with ExcessProfileEstimator](#working-with-ExcessProfileEstimator)
- [IRF API](#irfs)
  * [Initialisation](#initialisation)
  * [Data access](#data-access)
- [Map API](#map-api)

# Datastore and data handling

## Filtering incomplete observations

* Users can now pass the list of required IRFs when selecting observations in the `DataStore` by adding an argument of `dict` type: `required_irfs`. See [`DataStore.get_observations()`](https://docs.gammapy.org/dev/api/gammapy.data.DataStore.html#gammapy.data.DataStore.get_observations)


```diff
+ observations = datastore.get_observations(obs_id=obsids, skip_missing=True, required_irf=["edisp", "aeff", "psf"])
```

# Dataset creation and data reduction Makers

## Creating a Region object from a ds9 string

* Gammapy now use [regions v0.5](https://astropy-regions.readthedocs.io/en/v0.5/). The latter provides an easier way to handle collection of regions with the [`Regions`](https://astropy-regions.readthedocs.io/en/v0.5/api/regions.Regions.html) API. In particular, it helps parsing regions strings and files. Consequently, Gammapy no longer provides a convenience method to create region objects from ds9 strings but rather relies on `RegionGeom.create` or `Regions.Parse` to do so.
```diff
+ from gammapy.maps import RegionGeom
+ region = RegionGeom.create("ircs;circle(83.63, 22.01, 0.1)").region
```
or
```diff
+ from regions import Regions
+ region = Regions.parse("ircs;circle(83.63, 22.01, 0.1)")[0]
```
instead of:
```diff
- from gammapy.utils.regions import make_region
- region = make_region("ircs;circle(83.63, 22.01, 0.1)")
```

## Creating a SpectrumDataset

* `SpectrumDataset.create` now takes a `RegionGeom` argument rather than a region.
See [`SpectrumDataset.create`](https://docs.gammapy.org/dev/api/gammapy.datasets.SpectrumDataset.html#gammapy.datasets.SpectrumDataset.create)
In the v0.19 release, one has to use the following syntax:
```diff
+ geom = RegionGeom.create(region=on_region, axes=[energy_axis]) 
+ dataset_empty = SpectrumDataset.create(geom=geom, energy_axis_true=energy_axis_true) 
```
instead of:
```diff
- dataset_empty = SpectrumDataset.create(e_reco=e_reco, e_true=e_true, region=on_region)
```

## Computing the 1D reduced IRFs for extended sources

* To extract the spectrum of an extended sources it is necessary to average the IRFs rather than taking their value at the region center. This is now done automatically when passing the `user_region_center = False` argument to the `SpectrumDatasetMaker`. It is no longer required to go through the creation of a `MapDataset` and its later reprojection. See the [extended region tutorial](https://docs.gammapy.org/dev/tutorials/analysis/1D/extended_source_spectral_analysis.html#Create-the-makers)
```diff
+ maker = SpectrumDatasetMaker(selection=["counts", "exposure", "edisp"], use_region_center=False)
```

## Building an exclusion mask

* The `WcsGeom.region_mask` now returns a full `Map` object. It is no longer necessary to create it. You can also directly use the boolean operators on such maps:

If you have a list of `regions`, you can do:
```diff
+ mask_map = ~geom.region_mask(regions)
```

instead of:
```diff
- mask_data = geom.region_mask(regions, inside=False)
- mask_map = Map.from_geom(geom, data=mask_data)
```

# Datasets handling

## Getting the energy range of a Dataset

* To get the energy range of any Dataset, the `energy_range` method now returns two `Map` objects giving the minimum and maximum energy values over the whole spatial geometry of the Dataset. For spectra, they contain only a single value. The value can be accessed with the `.quantity` property of the `Map`.

```diff
+ energy_min, energy_max = dataset.energy_range()
+ energy_min.plot()
```
If you work with a spectrum:
```diff
+ energy_min, energy_max = dataset.energy_range()
+ print(energy_min.quantity)
```

# Modeling and Fitting

## Creating and running a `Fit` object

To provide a consistent and configurable interface, we changed the way `Fit` objects are created and run. Now all options are passed on `__init__` and the relevant datasets are passed when calling `.run()`. See this scheme used in various tutorials: [analysis 2](https://docs.gammapy.org/dev/tutorials/starting/analysis_2.html#Fit-the-model), [spectral analysis](https://docs.gammapy.org/dev/tutorials/analysis/1D/extended_source_spectral_analysis.html#Create-the-makers)

In v0.19, to perform a fit and check results, do:
```diff
+ fit = Fit(optimize_opts={"print_level": 1})
+ result = fit.run([dataset])
+ print(result["optimize_result"])
+ result["optimize_result"].parameters.to_table()
```

instead of:

```diff
- fit = Fit([dataset])
- result = fit.run(optimize_opts={"print_level": 1})
- print(result)
- result.parameters.to_table()
```

## Working with compound spectral models

For working with compound models, a slight fix is required. See: https://github.com/gammapy/gammapy/discussions/3705

# Estimators and the FluxPoints API

The API for the classes in `gammapy.estimators` has been restructured.

`FluxPoints`, the return type for `FluxPointsEstimators` has been deeply restructured. It used to depend on an `astropy.Table` object with different possible structures. This was not ideal because the table used to depend on the spectral type (`dnde`, `flux` etc) and was not consistent with e.g. the way lightcurve are stored. 
It is no longer the case. Gammapy now uses a unified internal format based on `Map` objects. This way one can store flux maps produced by `TSMapEstimator` and regular flux points in a consistent API scheme, the main difference lying in the `Geom` object used: `WcsGeom` for maps or `RegionGeom` for spectral flux points or lightcurves. This allows a more uniform handling, independent of the serialization data format.

`TsMapEstimator`, `ExcessMapEstimator` and `ASmoothMapEstimator` now return `FluxMaps` instead of a dictionary of maps.

## Accessing different flux quantities

The new `FluxPoints` and `FluxMaps` classes allow you to directly access different SED flux types without converting the flux object to a different sed type. 

```diff
+ flux_point.dnde.quantity
+ flux_point.e2dnde.quantity
```
instead of:
```diff
- flux_point.to_sed_type("e2dnde")
```


## Plotting flux quantities

### Flux points

Plotting different flux quantities is possible without changing the `FluxPoints` object itself. Note that the way `SpectralModel.plot()` works has been adapted to follow the same syntax.

```diff
+ ax = flux_point.plot(sed_type="e2dnde")
+ spectral_model.plot(energy_bounds=[01, 10] * u.TeV, ax=ax, sed_type="e2dnde")
```
 
Note that `plot` now takes `energy_bounds` instead of `energy_range`
### Flux maps

The same is true for `FluxMaps` except that you directly plot the map object:
```diff
+ flux_map.e2dnde.plot()
# or equivalently
+ flux_map["e2dnde"].plot()
```

Since the `ExcessMapEstimator` returns `FluxMaps`, adapt as
```diff
- result_estimator['excess'].plot()
+ result_estimator.npred_excess.plot()
# similarly 
- result_estimator['ul']
+ result_estimator.npred_excess_ul
```

To save maps, simply
```diff
+ result_estimator.write()
```
instead of saving each map individually

## Accessing the flux points table

- Since they are now stored as `Map` objects, it is necessary to create the flux points table. It is done the following way:
```diff
+ table = flux_points.to_table(sed_type="dnde", formatted=True, format="gadf-sed")          # in dnde
+ table = flux_points.to_table(sed_type="flux", formatted=True, format="gadf-sed")          # in flux
```

instead of:
```diff
- flux_points.table_formatted                                 # in dnde
- flux_points.to_sed_type("flux").table                       # in flux
```

## Creating FluxPoints from a Table

Earlier FluxPoints was a simple wrapper around an `astropy.table.Table`, so, creating from a table was 
```diff
- flux_points = FluxPoints(table) 
```

Now, you must 
```diff
+ flux_points = FluxPoints.from_table(table) 
```



## Stacking flux points / unique energy definition
In Gammapy v0.19 the `FluxPoints.stack()` method was removed. It is now recommended to handle flux points independently for SED fits:

```diff
+ datasets = Datasets()
+ for name, fp in zip(["3fhl", "hess", "magic"], [fp_3fhl, fp_hess, fp_magic]):
+    d = FluxPointsDataset(data=fp, name=name)
+    datasets.append(d)
+ result = fit.run(datasets=datasets)
```
Instead of:
```diff
- flux_points = FluxPoints.stack([fp_3fhl, fp_hess, fp_magic])
- dataset = FluxPointsDataset(data=flux_points)
- fit = Fit(datasets=[dataset])
```
This is demonstrated in https://docs.gammapy.org/0.19/tutorials/analysis/1D/sed_fitting.html. In addition `FluxPoints` now requires that the energy definition is unique, this means flux points cannot be overlapping nor have multiple entries for the same energy. Instead they should be handled independently with multiple `FluxPointsDatasets` as shown above.

## Changing upper limits threshold

Of course you no longer can change the contents of the `FluxPoints` by changing the contents of the `table` attribute. So that this will no longer work:
```diff
- flux_points.table["is_ul"] = flux_points.table["ts"] < 4
```

It is now no longer needed to set the `is_ul` entry, but it set by default to `True` is the `sqrt_ts` is lower than the requested level for the number of sigma of ULs.
If you want to change that you can do:
```diff
+ flux_points.meta["sqrt_ts_threshold_ul"] = 3

# OR

+ flux_points.is_ul = flux_points.ts < 4
```

## Working with lightcurves

Lightcurves are now also contained in a `FluxPoints` object. This allows to easily store multiple energy bands in a single object. This also allows to keep track of the times in a regular `FluxPoints` object in a natural manner.

If you run the `LightCurveEstimator`, you will obtain the `lc` object which you can explore this way:
```diff
+ table = lc.to_table(format="lightcurve", sed_type="flux")
+ table["time_min", "time_max", "e_min", "e_max", "flux", "flux_err"]
```
instead of
```diff
- lc.table["time_min", "time_max", "e_min", "e_max", "flux", "flux_err"]
```

To plot the light curve, you can still use:
```diff
+ lc.plot()
```
But if you have more than one energy bin in your light curve you will have to specify this has to be plotted vs time:
```diff
+ lc.plot(axis_name="time")
```

## Working with ExcessProfileEstimator

The `ExcessProfileEstimator` has been replaced by the `FluxProfileEstimator`

# IRFs
The IRF API has been refactored with a few relevant changes:

## Initialisation
All IRF classes will take a list of `MapAxis` instead of the individual ones:

```diff
aeff = EffectiveArea2D( 
+    axes=[energy_axis_true, offset_axis],
    data=data,
    meta=None,
    interp_kwargs=None,
)
```

Instead of:
```diff
aeff = EffectiveArea2D( 
-    energy_axis_true=energy_axis_true,
-    offset_axis=offset_axis,
    data=data,
    meta=None,
    interp_kwargs=None,
)
```
## Data access
For Gammapy v0.19 the `NDDataArray` has been removed and the data is directly exposed as an `numpy.ndarray` and `Quantity` objects:

```diff
+print(np.max(aeff.data))
+print(np.max(aeff.quantity))
```

Instead of:
```diff
-print(np.max(aeff.data.data.value))
-print(np.max(aeff.data.data))
)
```

To compute the irfs at a particle value, simply call `evaluate` which returns a numpy array

```diff
+ aeff.evaluate(offset=0.5*u.deg)
```

instead of 
```diff
- aeff.to_effective_area_table(offset=0.5*u.deg)
```


# Map API
The `WcsNDMap.plot` method will return only a single `Axes` object instead of a `(fig, ax, cbar)` tuple. In case you still need access to the figure and colorbar instance (but only then), you can use:
```diff
+ax = m.plot()
+fig = ax.figure
+cbar = ax.images[-1].colorbar
```

Instead of:
```diff
-fig, ax, cbar = m.plot()
```