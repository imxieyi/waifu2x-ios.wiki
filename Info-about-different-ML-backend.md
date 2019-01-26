**NOTICE: This page is not intended for average users. Please leave settings unchanged if you don't understand topics below.**

## MPSCNN

New default backend since v3.3. It is implemented in [Metal Performance Shaders][1] without Core ML. It has significantly better performance compared with original Core ML implementation. However it doesn't support devices with CPU older than A8 (iPhone 6/6 Plus).

### Crop Size

Larger crop size can slightly increase performance at the cost of more memory usage, especially when `Double Buffer` option is disabled.

### Double Buffer

Enabling this option can increase performance at the cost of double memory usage.

With this option enabled the GPU command queue will hold two command buffers at the same time, which can ensure that GPU is 100% utilized all the time. 

**Single buffer:**

![Single buffer][2]

**Double buffer:**

![Double buffer][3]

## Core ML

Legacy backend based on [Core ML][4]. It has better compatibility especially with older devices.

### Disable Metal on Alpha

Alpha channel is processed separately in Core ML mode since it is pretty tricky to add custom computing kernels in Core ML. By default this process is done on GPU. However if this doesn't work on your device, you should enable this option and run this process on CPU instead, which is extremely slow. If the image is too large to allocate GPU buffer, it will automatically fall back to CPU mode.

## CPU Only

There are reports that Core ML produces weird results on A12/A12X Bionic chips, see [#8][4] for more information. This option is a workaround for such issue.

[1]: https://developer.apple.com/documentation/metalperformanceshaders
[2]: https://raw.githubusercontent.com/imxieyi/waifu2x-ios/master/assets/singlebuffer.svg
[3]: https://raw.githubusercontent.com/imxieyi/waifu2x-ios/master/assets/doublebuffer.svg
[4]: https://github.com/imxieyi/waifu2x-ios/issues/8
