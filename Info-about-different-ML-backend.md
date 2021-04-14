## TL;DR
If your device does not contain ANE (Apple Neural Engine), always use MPSCNN. To learn if your device contains ANE, please click [here](https://github.com/hollance/neural-engine/blob/master/docs/supported-devices.md).

If your device contains ANE, use Core ML if you cannot see the difference of output images from MPSCNN and Core ML.

## [MPSCNN](https://developer.apple.com/documentation/metalperformanceshaders/convolutional_neural_network_kernels)

MPSCNN runs purely on GPU. In this app it uses FP32 to store intermediate results. Output images are identical to [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe).

### Crop Size

Larger crop size can slightly increase performance at the cost of more memory usage, especially when `Double Buffer` option is disabled.

### Double Buffer

Enabling this option can increase performance at the cost of double memory usage.

With this option enabled the GPU command queue will hold two command buffers at the same time, which can ensure that GPU is 100% utilized all the time. 

**Single buffer:**

![Single buffer][2]

**Double buffer:**

![Double buffer][3]

### Benchmarks

|Crop Size|Buffer|Time(s)|Memory(GB)|
|---------|------|-------|----------|
|128      |Single|34.1   |0.43      |
|256      |Single|32.9   |0.77      |
|384      |Single|29.9   |0.70      |
|128      |Double|32.2   |0.54      |
|256      |Double|31.1   |1.07      |
|384      |Double|29.1   |1.07      |

\* Memory usage represents peak usage of the whole app. It also includes memory used by GPU.

Device: iPad Pro 10.5 (A10X)

Image size: `3000*3328`
Model: `up_anime_noise2_scale2x_model`

## [Core ML][4]

Core ML automatically decides which device to run neural networks on. It always uses FP16 to store intermediate results. As a result the quality of output images is slightly worse. But it is significantly faster on devices with ANE.

### Engine

You can manually decide whether to use GPU/ANE or not. **By selecting ANE does not guarantee the model to run on ANE.** To learn more about ANE, please go to [hollance/neural-engine](https://github.com/hollance/neural-engine#table-of-contents). As of writing (2020-10), all layers of SRCNN run on ANE except for the last deconvolution layer of upscaling models.

## [Batch Size](https://stats.stackexchange.com/questions/153531/what-is-batch-size-in-neural-network)

Larger batch size means larger RAM usage. On devices with ANE, increasing batch size can significantly increase processing speed.

## Quality Comparison
|Backend & Engine|PSNR(dB)|
|---|---|
|iPhone 11 Core ML ANE|40.275|
|iPhone 11 MPSCNN GPU|40.360|
|M1 Mac Core ML ANE|40.350|
|M1 Mac MPSCNN GPU|40.360|

PSNR: Higher means better.
Compared on 213 anime-style illustrations. Scaled to 2x. Downsampling method is PIL.Image.ANTIALIAS.

[1]: https://developer.apple.com/documentation/metalperformanceshaders
[2]: https://raw.githubusercontent.com/imxieyi/waifu2x-ios/master/assets/singlebuffer.svg
[3]: https://raw.githubusercontent.com/imxieyi/waifu2x-ios/master/assets/doublebuffer.svg
[4]: https://developer.apple.com/documentation/coreml
