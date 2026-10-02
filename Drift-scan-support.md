A collection of materials related to the implementation of support for drift scan observations.


## Refactor `makers/utils.py`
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