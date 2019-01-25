**NOTICE: This page is not intended for average users. Please leave settings unchanged if you don't understand topics below.**

## MPSCNN

New default backend since v3.3. It is implemented in [Metal Performance Shaders][1] without Core ML. It has significantly better performance compared with original Core ML implementation.

### Crop Size

Larger crop size can slightly increase performance at the cost of more memory usage, especially when `Double Buffer` option is disabled.

### Double Buffer

Enabling this option can increase performance at the cost of double memory usage.

With this option enabled the GPU command queue will hold two command buffers at the same time, which can ensure that GPU is 100% utilized all the time. 


[1]: https://developer.apple.com/documentation/metalperformanceshaders

