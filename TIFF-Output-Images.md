# Output Formats
## Color Managed
The color managed image is the calibrated image of the artwork. Currently, if a separate target image is used, only the calibrated artwork image is outputted. The image is a 16 bit, uncompressed, [ProPhoto RGB](https://en.wikipedia.org/wiki/ProPhoto_RGB_color_space) tiff.

Filename: `BeyondRGB_CM_<UNIX timestamp>.tiff`

### TIFF properties:
| Tag             | Value       |
|-----------------|-------------|
| Artist (more info below)| Custom JSON data |
| Width           | Image width |
| Height         | Image height |
| SamplesPerPixel | 3           |
| BitsPerSample   | 16          |
| RowsPerStrip    | 1           |
| PhotoMetricInterpretation | RGB |
| PlanarConfiguration | Chunky  |
| ICC Profile | ProPhoto.icm binary |
| Orientation     | Top Left     |
| Software     | BTRGB v<X.X.X> |
| Make (if found in RAW) | Camera make |
| Model  (if found in RAW) | Camera model |

### Artist Tag:



## Spectral Tiff

Filename: `BeyondRGB_SP_<UNIX timestamp>.tiff`