Thanks for downloading / updating waifu2x 4.x from App Store!

For most information please refer to [AppStore Version Help Page](https://github.com/imxieyi/waifu2x-ios/wiki/AppStore-Version-Help-Page).

## About Network Usage
This app does not need network access to work. However, it uses [Google Firebase](https://firebase.google.com/) to collect anonymous analytics and crash data (no image data is collected). It also needs network to download remote configuration to experiment new features.

## About Mac Catalyst Version ([waifu magnifier](https://apps.apple.com/us/app/id1479332784))
Generally it is the same as iOS version. There are a few modifications:
- Photos API on macOS does not provide original version of images. Adding from the album is thus removed.
- macOS allows writing files directly to user-selected path. Output images are saved to destination instead of temp directory on iOS.
- macOS version supports command line interface (CLI).
- macOS version is a paid app without additional in app purchases.

## Report Issues
SwiftUI is a new framework, thus it is not as stable as UIKit. So there are a lot more issues on older iOS versions. I have already tried my best to workaround most of them. **Please report issues only if it is reproducible on the latest iOS version.** Use built-in email or GitHub issues to report problems. App Store comments cannot be replied efficiently and I won't check it frequently.

## Known Issues in SwiftUI
- Sometimes the image cell will disappear on iPad. This will happen more frequently on iOS 13.2-13.3. If this happens, please rotate the screen and the image should appear again.
- Sometimes the height of some rows will be wrong, resulting in cell overlap. On iPad this can also be solved by rotating screen. On iPhone there is currently no solution, but it won't happen as frequent as iPad.
- On iOS 14 beta 4 after adding images the screen is still blank.