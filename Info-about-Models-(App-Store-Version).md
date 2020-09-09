# TL;DR
Have a try using [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe/releases).

# Quality Benchmark

||SRCNN|CUnet|
|---|---|---|
|PSNR (Core ML)|39.205|N/A|
|PSNR (MPSCNN)|39.446|41.154|
|PSNR (waifu2x-caffe)|39.637|41.152|

**PSNR:** Peak Signal-to-Noise Ratio, higher means the image is closer to the original (ground truth).

*Averaged on 91 anime-style illustrations, scaled to 2x. Downsample method is [PIL.Image.ANTIALIAS](https://pillow.readthedocs.io/en/3.0.0/reference/Image.html#PIL.Image.Image.resize).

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

**Will CUnet be open-sourced?**

No. I made [CoreML-MPS](https://github.com/imxieyi/CoreML-MPS) into an "abstract MPSCNN model runner" to support both SRCNN and CUnet with the same engine. So that most of code are exactly the same. The only difference is the creation of ML graph. I don't think it is worth opening the source of how to build CUnet graph on MPSCNN.

**How did you convert the models?**

Core ML is missing some features used by CUnet model. So that you just cannot convert the original caffe model directly to Core ML. Another issue is that Core ML has a ton of internal optimizations. Although it can improve performance, sometimes it will sacrifice precision and worsen the quality of output images. What I did was just exporting weights from caffe model and built the graph in MPSCNN by hand (very tedious). In this way I can make sure the model is running at the highest precision possible.

**Will there be more models added in the future?**

I have plan to do so. But cannot promise on anything.