By default `IOS` releases are published and used as dynamic frameworks. But top-level build script (`ios.sh`) generates universal binaries too and it is possible to use them if it is not possible to import dynamic frameworks.

[v2.1.1 IOS Universal Binaries](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v2.1.1.universal), [v3.0](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v3.0) and [v3.1](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v3.1) releases include universal IOS binaries for all `MobileFFmpeg` packages. Some releases include only `shared` binaries and some include both `shared` and `static` binaries. You can import them to your project using instructions below. 

<br/>

**1.** Choose one of the packages, download `mobile-ffmpeg-<package-name>-universal.zip` file from the releases page and extract it. 

:warning: Please note that shared libraries needs `strip-frameworks.sh` script but early shared universal releases don't include this script. So if your package doesn't include it, download [strip-frameworks.sh](https://github.com/tanersener/mobile-ffmpeg/blob/master/tools/release/ios/strip-frameworks.sh) into your `mobile-ffmpeg-<package-name>-universal` folder

<br/>
  
**2.** Drag & drop extracted `mobile-ffmpeg-<package-name>-universal` folder to your project root in `Xcode`

   <img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/2.png" width="300">
<p>
<br/>
 
**3.** If `mobile-ffmpeg-<package-name>-universal` folder is not copied to your project directory (outside `Xcode`), copy it manually

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/3.png" width="300">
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

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/7.png" width="600">
<p>
<br/>

**8.** Add all shared/static libraries under `mobile-ffmpeg-<package-name>-universal/lib` to `Build Phases` -> `Embed Frameworks` section

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v2.x/docs/assets/ios-universal/8.png" width="600">
<p>
<br/>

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
<p>
<br/>

**10.** (Shared binaries only) Select `Build Phases` section and add a `New Run Script Phase` as the last phase. Then put the following line inside the run script

```
bash "$BUILT_PRODUCTS_DIR/$EXECUTABLE_FOLDER_PATH/strip-frameworks.sh"
```

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v3.x/docs/assets/ios-universal/10.png" width="600">