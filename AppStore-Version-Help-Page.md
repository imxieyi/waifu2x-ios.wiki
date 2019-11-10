**Thanks for downloading waifu2x-ios from App Store!**

# How to use
## Step 1: Pick Images
- Tap "From Photos" to select images from the album, which needs access to your photo library.
- Tap "From Files" to select images from the file browser.

![Main Interface](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/main.jpg)

- Use share menu in other applications.

![Share Menu](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/share_menu.jpg)

- Use drag & drop on iPad.

**All of the above methods support multiple selection.**

Since v3.4.0 there is no more difference between single and batch mode. **DO NOT** pick too many images at a time since it will significantly heat up your device and drain the battery.

Image source: [https://www.pixiv.net/member_illust.php?mode=medium&illust_id=60888049](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=60888049)

## Step 2: Setup
Set parameters for model that you like to run. You can add more images to the queue by dropping images into the image view on the left on iPad.

![Setup](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/setup.jpg)

Image source: [https://www.pixiv.net/member_illust.php?mode=medium&illust_id=49017180](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=49017180)

## Step 3: Processing
Wait for it to complete. Since v3.4.0, images **WILL NOT** be automatically saved.

It is **NOT RECOMMENDED** to continue if you receive warning about memory. All progress **WILL BE LOST** if the process is interrupted either manually or automatically.

## Step 4: Complete
After all processes are completed, you can manually save resulting images to your photo library (just by tapping 'Save to gallery'). You can also tap `Action` to invoke system share menu, from which you can export resulting images to files. From `Preview` you can compare results and view more details of the images.

# Output Formats
By default output images are in `PNG` format. You can change it to `JPEG` or `HEIF`(from v3.4.1) in `Preferences`. Please note that `JPEG` format saves a lot of space (about 90%) at the cost of image quality. `HEIF` saves even more space. **`JPEG` format is not capable of saving transparency information.** Image quality setting for `HEIF` is only applicable if you export to files. If you save `HEIF` to the album, iOS will further compress it internally.

# URL Scheme
You can use `waifu2x://` to launch this app in other applications (e.g. Shortcuts).

# Transparency Support
Alpha channel on transparent images is scaled using [Bicubic interpolation](https://en.wikipedia.org/wiki/Bicubic_interpolation). By default it is done on GPU. However, if the image is too large for your device to process (generally more than 8192px), it automatically falls back to [Core Image](https://developer.apple.com/documentation/coreimage). If it still fails, CPU will be used. In this way, please wait patiently since such algorithm is much slower on the CPU.

# About Metal
[Metal](https://developer.apple.com/metal/) is used to do some acceleration. Every image should be expanded by 7px before being processed. By default it is done on CPU. You can manually enable the option in `Preferences` to speed it up on GPU.

# Principles
It uses [Convolutional Neural Network](https://en.wikipedia.org/wiki/Convolutional_neural_network) to process blocks of image data. The models are running on [Core ML](https://developer.apple.com/documentation/coreml). For more details, please refer to [waifu2x](https://github.com/nagadomi/waifu2x).

# About Tip
This app is free to use without advertisements. The code of core function is open-source. If you feel this app useful, please consider giving me a cup of coffee from the drop-down menu on the right top corner of the app!

# Reporting problems
If you find a bug or have an idea of improvement, you can use one of the following ways to report it:
1. If the app crashes, you can enable crash report in **Preferences**. It will automatically upload crash reports once you restart the app after crashing.
2. Send feedback mail in **About**.
3. Create an issue in this repository.

# Credits
## Models
 - [waifu2x](https://github.com/nagadomi/waifu2x)
 - [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe)
 - [waifu2x-new](https://github.com/chungexcy/waifu2x-new)
## UI
 - Designed by [HansWanglin](https://github.com/Hanswanglin) and me
 - Japanese translation by [plasmas](https://github.com/plasmas)
 - [UICircularProgressRing](https://github.com/luispadron/UICircularProgressRing)
 - [Firebase](https://firebase.google.com/)
 - [BSImagePicker](https://github.com/mikaoj/BSImagePicker)
 - [OpenCC](https://github.com/BYVoid/OpenCC)
 - [Iconfont](http://iconfont.cn/)
## Images
 - App icon background from [Pixiv - Capura.L](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=47584909)
 - [Pixiv](https://www.pixiv.net/)
 - [Pixabay](https://pixabay.com/)