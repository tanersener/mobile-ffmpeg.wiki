``ios.sh`` builds FFmpeg and MobileFFmpeg for IOS platform. 

By default five architectures (armv7, armv7s, arm64, i386 and x86_64) are built without any external libraries enabled. When compilation ends a universal fat binary and an IOS framework is created with enabled architectures inside.

Options can be used to disable architectures and/or enable external libraries.

Usage: ``./ios.sh [OPTION]...``

```
Options:
  -h, --help			display this help and exit
  -V, --version			display version information and exit

Platforms:
  --disable-armv7		do not build armv7 platform
  --disable-armv7s		do not build armv7s platform
  --disable-arm64		do not build arm64 platform
  --disable-i386		do not build i386 platform
  --disable-x86-64		do not build x86-64 platform

Libraries:
  --full			enables all external libraries
  --enable-ios-zlib             build with built-in zlib
  --enable-fontconfig		build with fontconfig
  --enable-freetype		build with freetype
  --enable-fribidi		build with fribidi
  --enable-gnutls		build with gnutls
  --enable-gmp			build with gmp
  --enable-kvazaar		build with kvazaar
  --enable-lame			build with lame
  --enable-libass		build with libass
  --enable-libiconv		build with libiconv
  --enable-libtheora		build with libtheora
  --enable-libvorbis		build with libvorbis
  --enable-libvpx		build with libvpx
  --enable-libwebp		build with libwebp
  --enable-libxml2		build with libxml2
  --enable-opencore-amr		build with opencore-amr
  --enable-shine		build with shine
  --enable-speex		build with speex
  --enable-wavpack		build with wavpacks
  --reconf-LIBRARY		run autoreconf before building LIBRARY
```

#### Example Usage

##### 1. Default build
`ios.sh` is called without any options. FFmpeg is built for all five platforms without any external library support.

![](https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios_default.gif)

##### 2. Full build
`ios.sh` is called with `--full` option. FFmpeg is built for all five platforms with all external libraries enabled.

![](https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios_full.gif)

##### 3. Custom build
`ios.sh` is called with a series of `--enable-*`, `--disable-*` and `--reconf-*` options. Options define which platforms and libraries will be built, which libraries will be reconfigured.

![](https://github.com/tanersener/mobile-ffmpeg/blob/master/docs/assets/ios_custom.gif)