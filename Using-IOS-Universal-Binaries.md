By default `IOS` releases are published and used as dynamic frameworks. But top-level build scripts (`android.sh`, `ios.sh`) generate universal binaries too and it is possible to use them if it is not possible to import dynamic frameworks.

`v2.1.1` patch release includes both static and shared universal IOS binaries for `full` and `full-gpl` packages. You can import them to your project using instructions below. 

```
mobile-ffmpeg-full-2.1.1-ios-shared-universal.zip
mobile-ffmpeg-full-2.1.1-ios-static-universal.zip
mobile-ffmpeg-full-gpl-2.1.1-ios-shared-universal.zip
mobile-ffmpeg-full-gpl-2.1.1-ios-static-universal.zip
```

**1.** Choose one of the packages above, download `mobile-ffmpeg-<package-name>-universal.zip` from [v2.1.1 release](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v2.1.1) and extract it

  
**2.** Drag & drop extracted `mobile-ffmpeg-<package-name>-universal` folder to your project root in `Xcode`

   <img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/2.png" width="300">

 
**3.** If `mobile-ffmpeg-<package-name>-universal` folder is not copied to your project directory (outside `Xcode`), copy it manually

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/3.png" width="300">

  
**4.** Add `$(PROJECT_DIR)/mobile-ffmpeg-<package-name>-universal/include` to `Build Settings` -> `Header Search Paths`

  
**5.** Add `$(PROJECT_DIR)/mobile-ffmpeg-<package-name>-universal/lib` to `Build Settings` -> `Library Search Paths`

  
**6.** Import library headers without any prefix 

```
#import <MobileFFmpeg.h>
#import <MobileFFmpegConfig.h>
```
  
**7.** Add all shared/static libraries under `mobile-ffmpeg-<package-name>-universal/lib` to `Build Phases` -> `Link Binary With Libraries` section

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/7.png" width="600">

  
**8.** Add all shared/static libraries under `mobile-ffmpeg-<package-name>-universal/lib` to `Build Phases` -> `Embed Frameworks` section

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/8.png" width="600">