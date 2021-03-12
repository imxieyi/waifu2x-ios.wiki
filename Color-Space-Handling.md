## Wide-gamut Color Space
Most images are in sRGB color space. [Wide-gamut color space](https://en.wikipedia.org/wiki/Wide-gamut_RGB_color_space) images can represent much more colors. Most commonly used wide-gamut color space on iOS is [DCI-P3](https://zh.wikipedia.org/zh-cn/DCI-P3).

## "Preserve Color Space" Option
By default this option is disabled. Which means all images, regardless of color space, will be converted to sRGB before processing. If the original image is in DCI-P3, all information outside sRGB color space will be discarded. Most of the time you can hardly notice the difference.

If you do care about preserving wide-gamut color space, you can enable this option. It's recommended to also enable 16 bit color depth so that it won't produce ringing effect due to limited range of values.