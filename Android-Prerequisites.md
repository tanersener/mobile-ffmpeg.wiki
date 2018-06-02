1. The following packages are required by the build scripts.
```
autoconf automake libtool pkg-config gettext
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

3. Android builds require these additional packages.
- **Android SDK 5.0 Lollipop (API Level 21)** or later
- **Android NDK r16b** or later with LLDB and CMake as shown in [Android NDK Guide](https://developer.android.com/ndk/guides)
- **gradle 4.4** or later