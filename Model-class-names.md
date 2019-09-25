- Christoph, Axel, Régis (Gammapy lead devs)
- Sep 24, 2019

## Introduction

This is a proposal to rename the Gammapy model classes to something better and more consistent.
Recently we introduced gammapy.modeling and already previously had some discussions on model names (see [PIG 16](https://docs.gammapy.org/dev/development/pigs/pig-016.html#introduce-gammapy-modeling)).

Now, before tagging v0.14, is a very good time for renames, because we want to have good and uniform names for v1.0, and in v0.14 we already ship the new `gammapy.modeling`, so all users will have to update the imports in their scripts. Generally, the earlier, the better - we aim to do as much cleanup as we can for v0.14 and v0.15.

One big issue with the current names is that "Sky" appears for "source models" that contain spatial and spectral dependencies, as well as for 2D spatial models. Below we propose to improve this by calling spatial models "Spatial".

For now, we keep `SkyModelBase`, `SkyModel` and `SkyDiffuseCube`, and plan to re-discuss if / how to improve the class hierarchy there. E.g. if we add temporal dependencies, we don't want to add it twice, somehow the class hierarchy should reflect 2D, 3D, 4D well. But it's not clear how to do it, so that remains as-is for now. Gammalib has 3D cube at the spatial model level, adding a "spatial diffuse" sub-level, see [here](http://cta.irap.omp.eu/gammalib-devel/users/user_manual/modules/model.html)

There was an old proposal and some discussion on model names and class hierarchy in [PIG 7](https://github.com/gammapy/gammapy/blob/81d6cfc7f2268a35512c58c46e0924c4b04fed5f/docs/development/pigs/pig-007.rst). We didn't re-read and re-discuss this, probably we'll just close that PIG. Another thing we didn't look at now is [astromodels](https://astromodels.readthedocs.io) or [Gammalib](http://cta.irap.omp.eu/gammalib-devel/users/user_manual/modules/model.html) - we might do that in the coming weeks, not so much when it comes to class names, but concerning the tricky aspects of the class hierarchy and also at which levels to support which kinds of compound models.

## Base classes

We change `Sky` -> `Spatial` for 2D models, to avoid confusion around spatial vs source model.
We change `Time` -> `Temporal`, for consistency with `Spatial` and `Spectral`.


- Model (now: Model, GModel)
    - SkyModelBase (now: SkyModelBase, GModelSky)
        - SpatialModel (now: SkySpatialModel, GModelSpatial)
        - SpectralModel (now: SpectralModel, GModelSpectral)
        - TemporalModel (now: no base class, GModelTemporal)
    - SkyModels (now: SkyModels, GModels)
    - BackgroundModel (now: BackgroundModel, GModelData)

## SpectralModel subclasses

- CompoundSpectralModel (now: CompoundSpectralModel)
- NaimaSpectralModel (now: NaimaModel)
- ScaleSpectralModel (now: ScaleModel)
- ConstantSpectralModel (now: ConstantModel)
- PowerLawSpectralModel (now: PowerLaw)
- PowerLaw2SpectralModel (now: PowerLaw2)
- ExpCutoffPowerLawSpectralModel (now: ExponentialCutoffPowerLaw)
- ExpCutoffPowerLaw3FGLSpectralModel (now: ExponentialCutoffPowerLaw3FGL)
- SuperExpCutoffPowerLaw3FGLSpectralModel (now: PLSuperExpCutoff3FGL)
- SuperExpCutoffPowerLaw4FGLSpectralModel (now: PLSuperExpCutoff4FGL)
- LogParabolaSpectralModel (now: LogParabola)
- TemplateSpectralModel (now: TableModel)
- GaussianSpectralModel (now: SpectralGaussian)
- LogGaussianSpectralModel (now: SpectralLogGaussian)
- MeyerCrabSpectralModel (now: MeyerCrabModel)
- DarkMatterAnnihilationSpectralModel (now: DMAnnihilation)

`AbsorbedSpectralModel` and `Absorption` will remain as-is.
The `Absorption` class currently isn't a `SpectralModel` subclass, should be removed from the registry [here](https://github.com/gammapy/gammapy/blob/8c2f79aa051ae1bdde722840b0c492d560a4f678/gammapy/modeling/models/__init__.py#L39). We will re-consider these two classes that represent the complex case of a multiplicative and compact and possibly `exp`-transformed model later, it's not clear if `Absorption` should become a `Model` subclass or not at this point.

## SpatialModel subclasses

- PointSpatialModel (was: SkyPointSource)
- GaussianSpatialModel (was: SkyGaussian)
- DiskSpatialModel (was: SkyDisk)
- ShellSpatialModel (was: SkyShell)
- ConstantSpatialModel (was: SkyDiffuseConstant)
- TemplateSpatialModel (was SkyDiffuseMap)

## TemporalModel subclasses

- PhaseCurveTemplateTemporalModel (was: PhaseCurveTableModel)
- LightCurveTemplateTemporalModel (was: LightCurveTableModel)

## Composite models

Currently we have this:

- SkyModel (3D with spectral and spatial part)
- SkyModels (3D additive)
- CompoundSpectralModel (spectral additive or any arithmetic op really)
- No spatial or temporal composition
- ScaleModel (spectral)
- AbsorbedSpectralModel & Absorption (spectral)

Probably need to find a better more regular solution?
