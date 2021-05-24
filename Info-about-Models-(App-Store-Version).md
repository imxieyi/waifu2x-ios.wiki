# Quality Benchmarks

## Comparison with [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe/releases)

||SRCNN|CUnet|
|---|---|---|
|PSNR (Core ML)|39.641|N/A|
|PSNR (MPSCNN)|39.793|41.408|
|PSNR (waifu2x-caffe)|39.812|41.418|

*Averaged on 229 anime-style illustrations, scaled to 2x. Downsampling method is Lanczos in [Pillow](https://pillow.readthedocs.io/en/stable/handbook/concepts.html#PIL.Image.LANCZOS).

## Different Downsampling Methods

|Filter|Lanczos|SRCNN (Core ML)|SRCNN (MPSCNN)|CUnet|
|---|---|---|---|---|
|Bicubic|35.084|39.641|39.847|42.063|
|Bilinear|33.076|35.279|35.370|36.064|
|Box|35.297|39.981|39.988|41.375|
|Hamming|34.702|39.328|39.512|40.511|
|Lanczos|35.677|39.641|39.793|41.408|
|PS Bicubic Sharper*|33.694|34.463|34.462|34.845|
|PS Bicubic Smoother|35.377|39.862|40.031|41.609|

*PS stands for [Photoshop resampling methods](https://helpx.adobe.com/photoshop/using/resizing-image.html). Other methods are from [Pillow](https://pillow.readthedocs.io/en/stable/handbook/concepts.html#concept-filters).

**Averaged on 229 anime-style illustrations, scaled to 2x. Models are run on macOS version of waifu2x-ios.

***Note that different models used in this app were trained with different downsampling methods. Actual performance will vary between different images.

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