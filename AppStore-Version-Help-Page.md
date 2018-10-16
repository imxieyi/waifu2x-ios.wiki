**Thanks for downloading waifu2x-ios from App Store!**

# Important note for iPhone XS/XS Max/XR users
Due to incompatibility issue with the new neural engine on A12 chip, please enable **CPU Only** in **Preferences**.

# How to use
## Step 1
Tap to choose the style of the image that you would like to process. Tap "Batch Mode" to process multiple images in a row.

![main](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/main.jpeg)

Image source: [https://www.pixiv.net/member_illust.php?mode=medium&illust_id=60888049](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=60888049)

## Step 2
Pick an image from your photo library or pick multiple images in Batch Mode. The built-in image picker only allow one image at a time, so a third-party picker is used in Batch Mode. This will need **read access** to the photo library.

## Step 3
Set the parameters of model that you like to run.
**It is not recommended continuing if it warns about memory shortage.**

![setup](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/setup.jpeg)

Image source: [https://www.pixiv.net/member_illust.php?mode=medium&illust_id=49017180](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=49017180)

## Step 4
Wait for it to complete. Since v2.3, you can manually interrupt the process. In Batch Mode, output images are automatically saved to save memory usage.

![process](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/process.jpeg)

## Step 5 (Non-batch Mode)
After all processes are completed, you should manually save the resulting image to your photo library (just by tapping 'Save to gallery'). You can also tap `Action` to invoke system share menu.

![complete](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/finish.jpeg)

# Output Formats
By default output images are in `PNG` format. You can change it to `JPEG` in `Preferences`. Please note that `JPEG` format saves a lot of space (about 90%) at the cost of image quality. **If the image contains transparency information, it will always be saved in `PNG` format.**

# Transparency Support
Alpha channel on transparent images is scaled using [Bicubic interpolation](https://en.wikipedia.org/wiki/Bicubic_interpolation). By default it is done on GPU. However, if the image is too large for your device to process (generally more than 8192px), it automatically falls back to [Core Image](https://developer.apple.com/documentation/coreimage). If it still fails, CPU will be used. In this way, please wait patiently since it's much slower on CPU.

# About Metal
[Metal](https://developer.apple.com/metal/) is used to do some acceleration. Every image should be expanded by 7px before being processed. By default it is done on CPU. You can manually enable the option in `Preferences` to speed it up on GPU.

# Drag & Drop Support on iPad
Drop support:
![drop_main](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/drop_main.jpeg)
![drop_side](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/drop_side.jpg)

Drag support:
![drag](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/drag.jpeg)

# Principles
It uses [Convolutional Neural Network](https://en.wikipedia.org/wiki/Convolutional_neural_network) to process blocks of image data. The models are running on [Core ML](https://developer.apple.com/documentation/coreml). For more details, please refer to [waifu2x](https://github.com/nagadomi/waifu2x).

# About tip
This app is free to use without advertisements. The code of core function is open-source. If you feel this app useful, please consider giving me a cup of coffee using in-app purchase!

# Reporting problems
**Read [FAQ](https://github.com/imxieyi/waifu2x-ios/wiki/Frequently-Asked-Questions) and [Feature Requests and Bug Reports](https://github.com/imxieyi/waifu2x-ios/wiki/Feature-Requests-and-Bug-Reports) before you want to report a problem.**
If you find a bug or have an idea of improvement, you can use one of the following ways to report it:
1. If the app crashes, you can enable crash report in **Preferences**. It will automatically upload crash reports once you restart the app after crashing.
2. Send feedback mail in **About**.
3. Create an issue in this repository.
4. **(Not recommended)** Leave a review on App Store.

# Credits
## Models
 - [waifu2x](https://github.com/nagadomi/waifu2x)
 - [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe)
 - [waifu2x-new](https://github.com/chungexcy/waifu2x-new)
## UI
 - Designed by [HansWanglin](https://github.com/Hanswanglin) and me
 - Japanese translation by [plasmas](https://github.com/plasmas)
 - [M13Checkbox](https://github.com/Marxon13/M13Checkbox)
 - [UICircularProgressRing](https://github.com/luispadron/UICircularProgressRing)
 - [Whisper](https://github.com/hyperoslo/Whisper)
 - [Firebase](https://firebase.google.com/)
 - [BSImagePicker](https://github.com/mikaoj/BSImagePicker)
 - [OpenCC](https://github.com/BYVoid/OpenCC)
 - [Iconfont](http://iconfont.cn/)
## Images
 - App icon background from [Pixiv - Capura.L](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=47584909)
 - [Pixiv](https://www.pixiv.net/)
 - [Pixabay](https://pixabay.com/)