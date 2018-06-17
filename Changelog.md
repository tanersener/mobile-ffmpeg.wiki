All notable changes to this project will be documented in this file.

## [v1.x](https://github.com/tanersener/mobile-ffmpeg/tree/dev-v1.x) - Unreleased
- New external libraries supported: `expat`, `libilbc`, `opus` and `snappy`
- Support for GPL libraries; `x264` and `Xvid` added
- `fontconfig` dependency changed from `libxml2` to `expat` 
- Assembly enabled for `gmp` library on Android and IOS `x86`, `x86-64` architectures
- Better `ASMFLAGS` support for `ios.sh`
- `--reconf-LIBRARY` option enhanced to call `autoreconf` with different arguments
- `--rebuild-LIBRARY` option implemented
- Default values (enabled/disabled) of all build options added in top level build scripts
- Built-in IOS support added for `bzip2`, `Core Image` and `AudioToolbox`
- Licensed under `LGPL v3.0` or `GPL v3.0`

## [v1.0](https://github.com/tanersener/mobile-ffmpeg/tree/v1.0) - 04-06-2018
- Build scrips generated around `FFmpeg v3.4.2`
- Supports 5 Android and 5 IOS platforms
- 18 external libraries can be enabled for FFmpeg
- Shared libraries generated for both Android and IOS
- Built-in `zlib` supported for both Android and IOS
- Built-in `MediaCodec` support for Android
- Licensed under `LGPL v3.0`