# Output Formats

This document provides useful details about the output images as well as information that may be necessary for custom, programmatic processing of the images. Currently, if a separate target image is used, unfortunately only the color managed and spectral artwork images are outputted. The target image is not saved.

## Color Managed
The color managed image is the calibrated image of the artwork. The image is a 16 bit, uncompressed, [ProPhoto RGB](https://en.wikipedia.org/wiki/ProPhoto_RGB_color_space) tiff. Except for the artist tag, it is a standard tiff file and can be opened by common image viewers and editing programs. The artist tag contains the matrices that were used with the preprocessed spectral image to create the color managed image. 

The output filename is in the format: `BeyondRGB_CM_<UNIX timestamp>.tiff`. 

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

The JSON data contains three objects:
- `ColorSpace`: A string of the color space name.
- `Offset_opt`: A matrix containing the optimized offset values subtracted from every corresponding channel of each pixel in the preprocessed spectral image.
- `M_opt`: A matrix multiplied by the preprocessed spectral image (after `Offset_opt` was subtracted) to yield this color managed image.

The `cv_type` parameter of the matrix objects is the OpenCV matrix type identifier (like CV_32FC1). Currently, the matrix type is always CV_32FC1 so the bitmap data can be assumed as an array of 32-bit floating point numbers.

```
{
  "ColorSpace": "<Color space name>",
  "M_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  },
  "Offset_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  }
}
```

## Spectral Tiff
The spectral tiff is a stack of the preprocessed input channels. Although this image is not calibrated in anyway, the artist tag contains the optimized matrices used to create both the color managed image, and the calibrated 36-channel spectral reflectance stack. Each channel in the spectral reflectance stack represents the reflectance across the entire image for a given wavelength. The wavelengths of those 36-channels are in the range 380-730nm inclusively at 10nm increments.

The output filename is in the format: `BeyondRGB_SP_<UNIX timestamp>.tiff`