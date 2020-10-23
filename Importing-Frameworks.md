The recommended method to install `mobile-ffmpeg` in an iOS / tvOS project is to use `Cocoapods`. Adding `mobile-ffmpeg` dependency to the project's `Podfile` and running `pod install` is enough to complete the installation. `Cocoapods` will download necessary libraries and update the project files for you.

If `Cocoapods` is not available or you don't want to use `Cocoapods` on your project, you can install `iOS / tvOS` frameworks using instructions below.

<br/>

**1.** Download an iOS framework package or a tvOS framework package from [Releases](https://github.com/tanersener/mobile-ffmpeg/releases) page. 

  - iOS framework releases are files ending with `ios-framework` postfix (or `ios-xcframework` for `Main` releases), e.g., `mobile-ffmpeg-min-3.1-ios-framework.zip`

  - tvOS framework releases are files ending with `tvos-framework` postfix, e.g., `mobile-ffmpeg-video-4.2.2-tvos-framework.zip`

<br/>

**2.** Extract zip package in a temporary location and copy all frameworks (directories with `.framework` or `.xcframework` extension) into your project folder.

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios-frameworks/2.png" width="500">
<p>
<br/>

**3.** Open your project in `Xcode` and drag & drop all frameworks from Finder's project folder into your project window inside `Xcode`. 
- Make sure that `Framework Search Path` for `PROJECT_DIR` is set to `recursive` in `Xcode`
- Validate that `mobile-ffmpeg` frameworks listed under `Build Settings` are not marked as `Embed & Sign`. The correct setting for them is `Do Not Embed`

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios-frameworks/3.png" width="250">
<p>
<br/>

**4.** Add `libbz2`, `libc++`, `libiconv`<sup>4</sup>, `libz`, `CoreMotion`<sup>1</sup>, `GameController`<sup>2</sup>, `VideoToolbox`<sup>3</sup>, `Accelerate`<sup>5</sup> system libraries/frameworks to `Build Phases` -> `Link Binary With Libraries` section.

<sup>1</sup> - Required by `full` and `full-gpl` packages on iOS

<sup>2</sup> - Required by `full` and `full-gpl` packages

<sup>3</sup> - Required by `v3.0` or later, except tvOS LTS releases

<sup>4</sup> - Required by `v4.3.1` or later

<sup>5</sup> - Required when `rubberband` is enabled

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/development/docs/assets/ios-frameworks/4.png" width="400">