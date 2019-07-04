Building MobileFFmpeg on a host without internet connection is not possible by default. However with a few instructions it is possible to run top level build scripts successfully.

1. `ios.sh` and `tvos.sh` download [libav gas-preprocessor](https://github.com/libav/gas-preprocessor/raw/master/gas-preprocessor.pl) to compile assembly files on `armv7`, `armv7s`, `arm64` and `arm64e` architectures. If a working internet connection is not found both `ios.sh` and `tvos.sh` fail. By manually copying [libav gas-preprocessor](https://github.com/libav/gas-preprocessor/raw/master/gas-preprocessor.pl) file inside `mobile-ffmpeg/.tmp` folder it is possible to successfully execute `ios.sh` and `tvos.sh`.

2. The source code of GPL licensed libraries `libvid.stab`, `x264`, `x265` and `xvidcore` is not included in the repository and a working internet connection is required to download their sources. If your host doesn't have a working internet connection you need to manually download and copy appropriate packages inside `mobile-ffmpeg/.tmp` folder to enable them. 

    Use `grep "GPL_LIB_URL=" build/*-common.sh | grep -v local` command output to see the download paths for all four GPL libraries.