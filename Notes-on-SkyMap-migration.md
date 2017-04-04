This page is to collect working notes on the fermipy to gammapy SkyMap migration.

## List of Functions in fermipy Map class

### Methods
1. Collapse/marginalize dimension
2. Convert flattened index to/from multidimensional indices (xypix_to_ipix, ipix_to_xypix)
3. Convert map coordinates to pixel coordinates
4. Retrieve map values at coordinates
5. Interpolate map values at coordinates
6. Interpolate map values at SkyDIr
7. Coadd maps
8. Create from an HDU
9. Create from a FITS file 
`Map.create_from_fits` -> `SkyImage.read`
10. Create from parameters defining a WCS projection
11. Retrieve skydir for every pixel

### Properties
1. WCS object
2. Data vector
3. N pixels in each dim (shape)
4. Skydir of map center
5. Pixel of map center