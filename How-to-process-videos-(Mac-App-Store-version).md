# Overview
The macOS version (App Store) supports video processing via command line (upcoming feature). Input video is provided through [STDIN](https://en.wikipedia.org/wiki/Standard_streams). Result video is written to STDOUT.

To learn about general usage of the command line, please go to [this page](https://github.com/imxieyi/waifu2x-ios/wiki/Usage-for-Command-Line-(CLI)-on-macOS-Version).

The video filter in the app is a bit slower than the one in this repo ([Waifu2xFilter](https://github.com/imxieyi/waifu2x-ios/blob/master/waifu2x-ios/Waifu2xFilter.swift)) but it requires way less video RAM to work.

# Usage

## Arguments
Use `--raw` to enable video mode. The model type, scale factor and denoise level should also be specified. Please note that Core ML models do not support video processing.

## Data format
Frames are in 32-bit RGBA format (alpha channel is ignored but must be provided).

You must specify the resolution of input frames through command line arguments `--width` and `--height`. You must also calculate the size of resulting frames and provide it to the downstream program. Frame rate must also be provided if the downstream program is an encoder.

## Example
For example, to use `ffmpeg` to do both encoding and decoding, you can pipe two `ffmpeg` instances (decoder and encoder) with this app:
```bash
ffmpeg -i input.mp4 -pix_fmt rgba -f rawvideo - |
  waifu2x --model srcnn_mps -s 2 -n 3 --raw --width 1920 --height 1080 |
  ffmpeg -f rawvideo -pix_fmt rgba -s:v 3840x2160 -r 23.98 -i - -c:v libx264 output.mp4
```

The result video does not contain audio track. You can combine it with audio from the original video.