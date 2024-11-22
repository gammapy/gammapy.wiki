# Testing gammapy v1.3 release candidate

## Successes

| Name | rc| OS | python version| issue |
|------|---|----|---------------|-------|
| registerrier | 1.3rc1  | osx 14.2  |  3.11  |  none   |
| Kirsty Feijen | 1.3rc1  | Ubuntu 22.04.5 LTS  |  3.11.10  |  none   |
| Maxime Regeard | 1.3rc1 | osx 15.0.1 | 3.11.10 | none |

## Failures

| Name | rc| OS | python version| issue |
|------|---|----|---------------|-------|
|      |   |    |               |       |

## Notes

- Pinned dependencies versions
   - Change to astropy=6.1? 
- There is an issue currently with a circular import when reading a Map. I don't know why this is not spotted by CI...
```
from gammapy.maps import Map
map_ = Map.read("$GAMMAPY_DATA/cta-1dc-gc/cta-1dc-gc.fits.gz")
```
fails with:
```

ImportError: cannot import name 'FoVAlignment' from partially initialized module 'gammapy.irf' (most likely due to a circular import
```
