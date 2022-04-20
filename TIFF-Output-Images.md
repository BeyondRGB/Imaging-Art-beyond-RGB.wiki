# Output Formats

This document provides useful details about the output images as well as information that may be necessary for custom, programmatic processing of the images. Currently, if a separate target image is used, unfortunately only the color managed and spectral artwork images are outputted. The target image is not saved.

## Color Managed
The color managed image is the calibrated image of the artwork. The image is a 16 bit, uncompressed, [ProPhoto RGB](https://en.wikipedia.org/wiki/ProPhoto_RGB_color_space) tiff. Except for the artist tag, this is a standard tiff file and can be opened by common image viewers and editing programs. The output filename is in the format: `BeyondRGB_CM_<UNIX timestamp>.tiff`.

### TIFF properties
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

### Artist Tag

[test](../frontend/index.html)


## Spectral Tiff

Filename: `BeyondRGB_SP_<UNIX timestamp>.tiff`