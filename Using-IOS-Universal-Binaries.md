By default `IOS` releases are published and used as dynamic frameworks. But top-level build scripts (`android.sh`, `ios.sh`) generate universal binaries too and it is possible to use them if it is not possible to import dynamic frameworks.

`v2.1.1` patch release for `IOS` includes dynamic universal binaries for `full-gpl` package. You can import them to your project using instructions below. 

1. Download `mobile-ffmpeg-full-gpl-2.1.1-ios-universal-binary.zip` from [v2.1.1 release](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v2.1.1) and extract it

2. Drag & drop extracted `mobile-ffmpeg-universal` folder to your project root in `Xcode`



3. If `mobile-ffmpeg-universal` folder is not copied to your project directory (outside `Xcode`), copy it manually



4. Add `$(PROJECT_DIR)/mobile-ffmpeg-universal/include` to `Build Settings` -> `Header Search Paths`

5. Add `$(PROJECT_DIR)/mobile-ffmpeg-universal/lib` to `Build Settings` -> `Library Search Paths`

6. Import library headers without any prefix 

```
#import <MobileFFmpeg.h>
#import <MobileFFmpegConfig.h>
```

7. Add all dynamic libraries under `Build Phases` -> `Link Binary With Libraries` section

8. Add all dynamic libraries under `Build Phases` -> `Embed Frameworks` section