# Introduction
macOS version "waifu magnifier" supports command line interface. Due to certain limitations you have to perform additional steps to use it.

# Usage
1. Locate installation path (normally `/Applications/waifu2x.app/`)
2. In command line, enter executable path:
```bash
cd /Applications/waifu2x.app/Contents/MacOS
```
3. Print usages:
```bash
./waifu2x --help
```
4. If you want to use CLI in other places, please specify full path to the executable (for example `/Applications/waifu2x.app/Contents/MacOS/waifu2x --help`). Alternatively, you can add `/Applications/waifu2x.app/Contents/MacOS` to `PATH`. **Symlink won't work because of [rpath](https://en.wikipedia.org/wiki/Rpath) issues.**

# Grant Permissions
Due to [App Sandbox](https://developer.apple.com/documentation/security/app_sandbox) which is required for App Store, by default the app does not have access to any files on the disk.

To grant both read and write access to a directory, please drop the desired directory like below:

**If you cannot perform the drop, please restart the app and try again.**

![](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/drop_folder_mac.jpg)

Alternatively, you can drop root directory `/` to grant access to everything:

![](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/drop_root_mac.jpg)

After the permission is granted successfully, it will show a notice:

![](https://github.com/imxieyi/waifu2x-ios/raw/master/screenshots/drop_root_successful_mac.jpg)

You can then use the command line normally.