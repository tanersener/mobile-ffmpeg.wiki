By default `iOS` and `tvOS` releases are published and used as static frameworks. But top-level build scripts for these platforms (`ios.sh` and `tvos.sh`) generate universal binaries too and it is possible to use them if it is not possible to import frameworks.

[v2.1.1 IOS Universal Binaries](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v2.1.1.universal), [v3.0](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v3.0), [v4.2.LTS](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v4.2.LTS), [v4.2](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v4.2) and [v4.2.1](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v4.2.1) releases include universal iOS binaries for all `MobileFFmpeg` packages. You can import them to your project using instructions below. 

<br/>

**1.** Choose one of the packages, download `mobile-ffmpeg-<package-name>-universal.zip` file from the releases page and extract it. 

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

**8.** Add `libbz2`, `libc++`, `libz`, `CoreMotion`<sup>1</sup>, `GameController`<sup>1</sup>, `VideoToolbox`<sup>2</sup> system libraries/frameworks to `Build Phases` -> `Link Binary With Libraries` section.

<sup>1</sup> - Required by `full` and `full-gpl` packages

<sup>2</sup> - Required by `v3.0` or later

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios-frameworks/4.png" width="520">
<p>
<br/>