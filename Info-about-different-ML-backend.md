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

Legacy backend based on [Core ML][4]. It has better compatibility especially on older devices.

[1]: https://developer.apple.com/documentation/metalperformanceshaders
[2]: https://raw.githubusercontent.com/imxieyi/waifu2x-ios/master/assets/singlebuffer.svg
[3]: https://raw.githubusercontent.com/imxieyi/waifu2x-ios/master/assets/doublebuffer.svg
