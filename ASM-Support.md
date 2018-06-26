Build scripts of libraries try to enable all CPU optimizations possible. But some libraries do not support all architectures and configure/build operation fails.

Below you can find these libraries, asm is disabled for them on the specified platforms.

### Android
- asm enabled for `x86` ABI in `libass`, `xvidcore` and `x264` libraries causes text relocation errors for `libavfilter.so`/`libavcodec.so`.

### IOS
- `gnutls` can not be built on `armv8` architecture with asm enabled.
- asm in `gmp` for `armv7`, `armv7s` and `arm64` architecture causes `configure` to fail with `configure: error: cannot determine how to define a 32-bit word`.
- `xvidcore` library fails for `i386` architecture when asm is enabled.