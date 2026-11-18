A collection of materials related to the implementation of support for drift scan observations.

# Goals
 * Observation should make the field of view frame
 * Maker should correctly handle the need to evaluate the IRF at multiple times during an observation due to the sky's rotation and calculate the correct "effective" IRF.

The second goal is currently not clear how to achieve. Firstly because there is no existing method to determine how many time steps are needed nor is it clear how to best handle "holes" in the GTI during an observation. Secondly it's not clear how to best calculate the "effective" IRFs for one run, in particular because many IRFs need to be weighted by exposure but the current machinery assumes the IRF makers only return a single "combined" IRF. It might be necessary to compute the exposure two times, or maybe it will be solved by some more complicated machinery. 

Alternatively, once a good number of valid time-steps are found for an observation could be split into smaller bits and each treated as a separate dataset for with only one IRF evaluation is needed, and then they get stacked using the existing machinery. 

# Plan

Priority to add full support for asymmetric IRFs over optimising for the Neutrino use case of very long datasets (~ 1 year).

Try to add support using the simplest possible change, then seek to find more optimised implementation. 

First step is to make a prototype with where an observation is split into smaller bits using the time step algorithm the background uses, each partial observation used to project IRFs to a IRFMap which is then stacked with as the code loops over the observations.

## Next step
Add support for the time averaging by simply splitting 30 min observation into 1 min time bins, project as usual, then stack `IRFMap`s.

# Other notes

## Time step finding
The determination of how many time steps are appropriate to accurately treat a given observation needs to take into account the total live time, the pointing mode (drift or point), the IRFs provided (Spatial 1D IRFs require fewer steps than Spatial 2D IRFs) and probably the zenith angle of the object during the observation.

## Hoist functionality in `makers/utils.py` to `MapDatasetMaker`
All maker utils take a pointing to create a field of view, but it makes more sense that the maker asks the observation for a field of view and passes that to the projection functions. Thus most of the maker utils should live in the MapDatasetMaker. 

Project tracking [here](https://github.com/orgs/gammapy/projects/43)

### Investigate current "external" use of these functions
The relevant functions are:

* `make_map_exposure_true_energy`
* `make_effective_livetime_map`
* `make_map_background_irf`
* `make_psf_map`
* `make_edisp_map`
* `make_edisp_kernel_map`

#### Uses of `make_map_exposure_true_energy`

* 2 times in `gammapy/makers/map.py`
* 1 times in `gammapy/irf/edisp/map.py`
* mentioned in pig-002
* shown 1 times in `examples/tutorials/details/irfs.py`

The situation in MapDatasetMaker with both a make_exposure and a maker_exposure_irf is a bit confusing and can probably be cleaned up.

#### Uses of `make_effective_livetime_map`

* shown 1 times in `examples/tutorials/details/makers.py`

#### Uses of `make_effective_livetime_map`

* 1 times in `gammapy/makers/map.py`

#### Uses of `make_psf_map`

* 1 times in `gammapy/makers/map.py`
* shown 1 times in `examples/tutorials/details/irfs.py`

#### Uses of `make_edisp_map`

* 1 times in `gammapy/makers/map.py`
* 1 times in `gammapy/irf/edisp/map.py`

#### Uses of `make_edisp_kernel_map`

* 1 times in `gammapy/makers/map.py`
* 1 times in `gammapy/irf/edisp/core.py`
* shown 1 times in `examples/tutorials/details/irfs.py`

# Investigating NonRotationTransformationWarning 

The astropy [documentation](https://docs.astropy.org/en/stable/coordinates/common_errors.html#object-separation) has a clear explanation of the issue at stake:

> [separation()](https://docs.astropy.org/en/stable/api/astropy.coordinates.BaseCoordinateFrame.html#astropy.coordinates.BaseCoordinateFrame.separation) gives the separation as measured in the frame of the [SkyCoord](https://docs.astropy.org/en/stable/api/astropy.coordinates.SkyCoord.html#astropy.coordinates.SkyCoord) object. So `star.separation(moon)` gives the angular separation in the ICRS frame. This is the separation as it would appear from the Solar System Barycenter. For a geocentric observer, `moon.separation(star)` gives the correct answer, since moon is in a geocentric frame.

The documentation also explains that a visible symptom of the issue with different origins for the two compared coordinate systems is that the separations calculated will differ depending on the order the coordinate frames are supplied to `separation()`. 

Using this I checked how much it might matter in practice, and created this example

```
t = Time("2010-05-22T00:00")
moon = SkyCoord(104.29 * u.deg, 23.51 * u.deg, 359367.3 * u.km, frame=GCRS(obstime=t))
origin = moon.transform_to(AltAz(location=location, obstime=obstime))
fov_frame = FoVAltAzFrame(origin=origin, location=location, obstime=obstime, fov_lon=0*u.deg, fov_lat=0*u.deg)

crab_sky_pos = SkyCoord(ra=83.63333333, dec=22.01444444, unit="deg", frame="icrs")
sky_geom = WcsGeom.create(npix=(300, 300), binsz=0.5, skydir=crab_sky_pos, proj="TAN")
skycord = sky_geom.to_image().get_coord().skycoord
fov_sep = fov_frame.separation(skycord)
sky_sep = skycord.separation(fov_frame)
diff = np.log10(np.abs(sky_sep-fov_sep).value)
```

Which produces the following plot:

<img width="472" height="390" alt="FrameSepDiff" src="https://github.com/user-attachments/assets/6138755e-6b45-4c5a-83ca-9144f267cd31" />

## Conclusion
The warning highlights a real issue, however we can manually ensure the correct order is always used and thus disable the warning. Implemented in [#6818](https://github.com/gammapy/gammapy/pull/6861)