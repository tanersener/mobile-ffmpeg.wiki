Starting from [v2.1.1 IOS Universal Binaries](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v2.1.1.universal) release, `MobileFFmpeg` releases publish iOS / tvOS universal binaries of all packages. You can import them into your project using instructions below. Note that, starting from `v4.3.2` `iOS` Main releases do not include universal binaries in order to support `Mac Catalyst`.
<br/>

**1.** Download an iOS universal binary package or a tvOS universal binary package from [Releases](https://github.com/tanersener/mobile-ffmpeg/releases) page and extract it.

  - iOS universal binary packages are files ending with `ios-static-universal` postfix, e.g., `mobile-ffmpeg-min-4.2.2-ios-static-universal.zip`

  - tvOS universal binary packages are files ending with `tvos-static-universal` postfix, e.g., `mobile-ffmpeg-video-4.2.2-tvos-framework.zip`

<br/>
  
**2.** Drag & drop extracted `mobile-ffmpeg-<package-name>-universal` folder to your project root in `Xcode`

   <img src="https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios-universal/2.png" width="260">
<p>
<br/>
 
**3.** If `mobile-ffmpeg-<package-name>-universal` folder is not copied to your project directory (outside `Xcode`), copy it manually

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios-universal/3.png" width="280">
<p>
<br/>
  
**4.** Add `$(PROJECT_DIR)/mobile-ffmpeg-<package-name>-universal/include` to `Build Settings` -> `Header Search Paths`

<br/>
  
**5.** Add `$(PROJECT_DIR)/mobile-ffmpeg-<package-name>-universal/lib` to `Build Settings` -> `Library Search Paths`

<br/>
  
**6.** Import library headers without any prefix 

```
#import <MobileFFmpeg.h>
#import <MobileFFmpegConfig.h>
```

<br/>

**7.** Add all shared/static libraries under `mobile-ffmpeg-<package-name>-universal/lib` to `Build Phases` -> `Link Binary With Libraries` section

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios-universal/7.png" width="600">
<p>
<br/>

**8.** Add `libbz2`, `libc++`, `libiconv`<sup>4</sup>, `libz`, `CoreMotion`<sup>1</sup>, `GameController`<sup>2</sup>, `VideoToolbox`<sup>3</sup>, `Accelerate`<sup>5</sup> system libraries/frameworks to `Build Phases` -> `Link Binary With Libraries` section.

<sup>1</sup> - Required by `full` and `full-gpl` packages on iOS

<sup>2</sup> - Required by `full` and `full-gpl` packages

<sup>3</sup> - Required by `v3.0` or later, except tvOS LTS releases

<sup>4</sup> - Required by `v4.3.1` or later

<sup>5</sup> - Required when `rubberband` is enabled

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/development/docs/assets/ios-frameworks/4.png" width="400">
<p>
<br/>