By default `IOS` releases are published and used as dynamic frameworks. But top-level build script (`ios.sh`) generates universal binaries too and it is possible to use them if it is not possible to import dynamic frameworks.

[v2.1.1 IOS Universal Binaries](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v2.1.1.universal), [v3.0](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v3.0) and [v3.1](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v3.1) releases include universal IOS binaries for all `Mobile FFmpeg` packages. You can import them to your project using instructions below. 

**1.** Choose one of the packages, download `mobile-ffmpeg-<package-name>-universal.zip` from the release and extract it

  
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


**9.** (Static binaries only) Add additional system libraries to `Build Phases` -> `Link Binary With Libraries` section

|        | <sup>VideoToolbox<sup>1</sup></sup> | <sup>CoreMotion<sup>1</sup></sup> | <sup>GameController<sup>1</sup></sup> | <sup>libz</sup> | <sup>libc++</sup> | <sup>libbz2</sup> |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| <sup>min</sup> | x |  |  | x |  | x |
| <sup>min-gpl</sup> | x |  |  | x | x | x |
| <sup>https</sup> | x |  |  | x |  | x |
| <sup>https-gpl</sup> | x |  |  | x | x | x |
| <sup>audio</sup> | x |  |  | x | x | x |
| <sup>video</sup> | x |  |  | x | x | x |
| <sup>full</sup> | x | x | x | x | x | x |
| <sup>full-gpl</sup> | x | x | x | x | x | x |

<sup>1</sup> - Required by `v3.0` or later. Earlier versions do not require these libraries

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v3.x/docs/assets/ios-universal/9-2.png" width="600">