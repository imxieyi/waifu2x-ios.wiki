Here are some of frequently asked questions. Read them carefully before you want to report your problem.

### Why did the app crash while processing?
If the app crashes in this step, it is mostly because of output image size is too large. The available RAM should at least larger than image buffers which sum up to about `width*height*12` bytes. The available RAM is about `800 MB` less than total RAM on devices with larger than 1 GB physical RAM.

### Why are there only 2x and 4x? I need 8x, 16x...
It is **not meaningful** to upscale an image to such large scales. I recommend you to read [Super-resolution imaging on Wikipedia](https://en.wikipedia.org/wiki/Super-resolution_imaging).

### The process finished but I couldn't save the image to album.
1. Check if this app have permission to save images.
2. The resulting image is too large to save in PNG format (might be fixed by adding JPEG option in the future).

### The resulting image in album looks low in resolution.
Wait a moment. It takes time for `Photos` app to load large images.

### I want to process multiple images at one time.
This app is not intended for heavy use. It works best if you just want to make a wallpaper look better on your device.