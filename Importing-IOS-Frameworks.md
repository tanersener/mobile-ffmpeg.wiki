There are two options to use `mobile-ffmpeg` frameworks in a project. 

The first and official way is to use `Cocoapods`. Adding `mobile-ffmpeg` dependency to the project `Podfile` and running `pod install` is enough to complete the installation. `Cocoapods` will download necessary libraries and update project files for you.

If `Cocoapods` is not available or it is not possible to use `Cocoapods` on your project, then you can install `IOS` frameworks yourself by applying the following steps.

<br/>

**1.** Download an `IOS framework` package from [Releases](https://github.com/tanersener/mobile-ffmpeg/releases) page. `IOS framework` releases are files ending with `ios-framework` postfix, e.g., `mobile-ffmpeg-min-3.1-ios-framework.zip`.

<br/>

**2.** Extract zip package in a temporary location and copy all frameworks (directories with `.framework` extension) into your project folder.

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v4.2/docs/assets/ios-frameworks/2.png" width="500">
<p>
<br/>

**3.** Open your project in `Xcode` and drag & drop all frameworks from Finder's project folder into your project window inside `Xcode`.

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v4.2/docs/assets/ios-frameworks/3.png" width="250">
<p>
<br/>

**4.** Add `libbz2`, `libc++`, `libz`, `CoreMotion`<sup>1</sup>, `GameController`<sup>1</sup>, `VideoToolbox`<sup>2</sup> system libraries/frameworks to `Build Phases` -> `Link Binary With Libraries` section.

<sup>1</sup> - Required by `full` and `full-gpl` packages in `v3.x` releases

<sup>2</sup> - Required by `v3.0` or later

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v4.2/docs/assets/ios-frameworks/4.png" width="500">