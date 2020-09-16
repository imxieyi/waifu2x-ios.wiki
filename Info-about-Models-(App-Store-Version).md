# Quality Benchmarks

## Comparison with [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe/releases)

||SRCNN|CUnet|
|---|---|---|
|PSNR (Core ML)|39.205|N/A|
|PSNR (MPSCNN)|39.446|41.154|
|PSNR (waifu2x-caffe)|39.637|41.152|

*Averaged on 91 anime-style illustrations, scaled to 2x. Downsampling method is [PIL.Image.ANTIALIAS](https://pillow.readthedocs.io/en/3.0.0/reference/Image.html#PIL.Image.Image.resize).

## Different Downsampling Filters

|Filter|Bicubic|SRCNN|CUnet|
|---|---|---|---|
|Box|34.968|40.294|41.745|
|Catrom|34.654|39.843|42.325|
|Lanczos|35.288|39.815|41.833|
|Sinc|35.150|40.137|42.279|
|PIL.Image.ANTIALIAS|34.404|40.242|42.004|
|PIL.Image.BILINEAR|32.881|35.879|36.662|
|PIL.Image.BICUBIC|34.738|40.311|42.681|
|[OpenCV LINEAR](https://docs.opencv.org/2.4/modules/imgproc/doc/geometric_transformations.html?highlight=resize#resize)|34.991|40.555|42.006|
|OpenCV CUBIC|35.959|35.851|36.136|

*Averaged on 213 anime-style illustrations, scaled to 2x. Models are run on macOS version of waifu2x-ios with MPSCNN backend.

*Note that different models used in this app were trained with different downsampling filters. Actual performance will vary between different images.

**[PSNR](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio):** Peak Signal-to-Noise Ratio, higher means the image is closer to the original (ground truth).

In the above benchmarks PSNR is calculated on all channels (RGB).

# Introduction
## SRCNN
The original waifu2x model, fast and produces great result.

In this App both Core ML and MPSCNN are available. Although Core ML is significantly faster on newer devices (A12+), it is highly recommended that you use MPSCNN since the result from MPSCNN is much more consistent.

Source code for Core ML version is in this repository. For MPSCNN version please navigate to [CoreML-MPS](https://github.com/imxieyi/CoreML-MPS).

## CUnet
Produces slightly better details than SRCNN. Consumes significantly more time and memory.

In this App only MPSCNN is available.

# FAQ
**Why does CUnet require purchase?**

I originally developed this App as a tech demo back in 2017. I never expected it to be as popular as it is now. This is also the reason why I kept it free to download and free of ADs.

However, almost 3 years has passed (as of mid-2020). The amount of time and energy I put into this App has been far beyond a tech demo. Some sort of income is important to keep me motivated to continue working on this App in the future.

SRCNN will always be free. But if you feel like using a slightly better model, please consider purchasing additional models. This is a one-time purchase and will be available on all your iOS devices.

**Where are the additional models hosted?**

On App Store server ([link](https://help.apple.com/app-store-connect/#/dev1f52cd4dd?sub=dev456315af2)).

**How did you convert the models?**

Core ML is missing some features used by CUnet model. So that you just cannot convert the original caffe model directly to Core ML. Another issue is that Core ML has a ton of internal optimizations. Although it can improve performance, sometimes it will sacrifice precision and worsen the quality of output images. What I did was just exporting weights from caffe model and built the graph in MPSCNN by hand (very tedious). In this way I can make sure the model is running at the highest precision possible.

**Will there be more models added in the future?**

I have plan to do so. But cannot promise on anything.