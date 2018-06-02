1. The following packages are required by the build scripts.
```
autoconf automake libtool pkg-config
```
2. These optional packages should be installed only if you want to build corresponding external libraries.
```
gcc cmake gperf yasm texinfo
```
- **cmake v3.9.x or later** required by libwebp
- **gcc** required by freetype, fribidi
- **gperf** required by fontconfig
- **texinfo** required by gmp on some platforms
- **yasm** required for libvpx on some platforms

3. IOS builds require these extra packages and tools.
- **IOS SDK 7.0.x** or later
- **Xcode 8.x** or later
- **Command Line Tools** from [Downloads for Apple Developers](https://developer.apple.com/download/more)
- **curl** and **lipo** utilities