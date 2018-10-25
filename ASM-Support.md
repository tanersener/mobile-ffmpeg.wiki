Build scripts of libraries try to enable all CPU optimizations possible. But some libraries do not support all architectures and configure/build operation fails.

Below you can find these libraries, asm is disabled for them on specified platforms.

### Android
- `gmp`: Enabling assembly produces `cannot locate symbol "__gmp_binvert_limb_table"` error when library is loaded.
- `libass`, `xvidcore`, `x264`: Enabling asm for `x86` ABI causes text relocation errors for `libavfilter.so`/`libavcodec.so`.
- `x265`: Assembly compilation fails for `arm64-v8a` architecture. It is possible to build `arm-v7a`, `arm-v7a-neon` and `x86` with assembly enabled but all three ABIs include relocation errors. Additionally, assembly on `x86-64` causes linking errors.

### IOS
- `gmp`: Enabling assembly on `armv7`, `armv7s` and `arm64` architecture causes `configure` to fail with `configure: error: cannot determine how to define a 32-bit word`.
- `gnutls`: Library can not be built on `armv8` architecture with asm enabled (compiling assembly files fail).
- `xvidcore`: Build fails for `i386` architecture when asm is enabled.
- `x265`: Assembly compilation fails for `arm64` architecture.