Starting from `v4.3.2`, `MobileFFmpeg` build scripts support building `Mac Catalyst` architecture. Build scripts use `x86-64-mac-catalyst` architecture name for `Mac Catalyst`.

It is recommended to use `--xcframework` option to build `MobileFFmpeg` with `MacCatalyst` support. `--xcframework` option builds `MobileFFmpeg` as a `xcframework` bundle in which both `x86-64` and `x86-64-mac-catalyst` can co-exist.

```
./ios.sh --xcframework

Building mobile-ffmpeg static library for iOS

Architectures: arm64, x86-64, x86-64-mac-catalyst
Libraries: none

```