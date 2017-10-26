**Thanks for downloading waifu2x-ios from App Store!**

**WARNING: DO NOT try to upscale photos taken by your device since they are always too large for mobile devices to process! If you still want to do that, it will likely to crash the application.**

# How to use
## Step 1
Choose the style of the image that you would like to process. Swipe to change, tap to confirm.

![main](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/main.png)

Image source: [https://www.pixiv.net/member_illust.php?mode=medium&illust_id=60888049](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=60888049)

**UPDATE in v1.3:** Since this version, you can directly choose style with 3D Touch on home screen.

<img src="https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/3dtouch.jpg" height="50%" width="50%">

## Step 2
Pick an image from your photo library.

**Notice: If you pick an image which is saved by 3rd party applications (eg. Twitter, Wechat, etc.), it is likely to result in glitched images. The good news is that images from [Pixiv](https://www.pixiv.net/) mobile app works perfectly with this app.** ~~The reason remains unknown.~~ If you want to help, please clone this repo and manually install it on your device.

**Update in App Store version 1.1:** I added a optional workaround for the issue above. Enable it only if you get glitched image.

## Step 3
Set the models that you like to run.

![setup](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/setup.png)

Image source: [https://www.pixiv.net/member_illust.php?mode=medium&illust_id=49017180](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=49017180)

## Step 4
Wait for it to complete.

![process](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/process.png)

**If you scale a large image on device with insufficient RAM (eg. 3000*3000 image on an iPhone 6s), it would result in an image with wrong size or even crash of the application.**

## Step 5
After all processes are completed, you should manually save the resulting image to your photo library (just by tapping 'Save to gallery').

![complete](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/finish.png)

# Principles
It uses [Convolutional Neural Network](https://en.wikipedia.org/wiki/Convolutional_neural_network) to process blocks of image data. The models are running on [Core ML](https://developer.apple.com/documentation/coreml). For more details, please refer to [waifu2x](https://github.com/nagadomi/waifu2x).

# ~~About tip~~
~~I have paid $99 for the developer account. It is not a small amount for an undergraduate student in China. So I added the in-app purchase function. Whether to give or not is fully up to you. Once I earn enough money to cover my developer account fee, I will remove IAP from this app.~~

**UPDATE in v1.2:** Since I only got $0.4 from this app, I removed IAP function in v1.2. **I will never add advertisements to this app. So if you find this app useful, please leave a 5-star review on App Store, thanks!**

# Credits
## Models
 - [waifu2x](https://github.com/nagadomi/waifu2x)
 - [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe)
 - [waifu2x-new](https://github.com/chungexcy/waifu2x-new)
## UI
 - Designed by [HansWanglin](https://github.com/Hanswanglin)
 - [M13Checkbox](https://github.com/Marxon13/M13Checkbox)
 - [UICircularProgressRing](https://github.com/luispadron/UICircularProgressRing)
 - [Whisper](https://github.com/hyperoslo/Whisper)
 - [Iconfont](http://iconfont.cn/)
## Images
 - App icon background from [Pixiv - Capura.L](https://www.pixiv.net/member_illust.php?mode=medium&illust_id=47584909)
 - [Pixiv](https://www.pixiv.net/)
 - [Pixabay](https://pixabay.com/)