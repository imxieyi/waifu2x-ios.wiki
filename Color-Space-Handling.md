## Color Space
Most images are in sRGB color space. Some images contain much wider color space. Most commonly used one on iOS is Display P3 derived from [DCI-P3](https://zh.wikipedia.org/zh-cn/DCI-P3).

## "Preserve Color Space" Option
By default this option is disabled. All images, regardless of color space, will be converted to sRGB before processing. If the original image is in Display P3, all information outside sRGB color space will be discarded. Most of the time you can hardly notice the difference.

If you do care about preserving wider color space, you can enable this option. It's recommended to also enable 16 bit color depth so that it won't produce ringing effect due to limited range of values.