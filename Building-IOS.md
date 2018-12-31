MobileFFmpeg build process for IOS platform includes two phases.

- **The First phase** compiles FFmpeg, MobileFFmpeg and external libraries using `Autotools` and/or `CMake`. When compilation ends, compiled libraries are stored under the `prebuilt` folder. 
  - To compile assembly files on `arm` architectures [libav gas-preprocessor](https://raw.githubusercontent.com/libav/gas-preprocessor/master/gas-preprocessor.pl) is downloaded and used during the build.

- **The Second phase** builds static universal (fat) libraries and MobileFFmpeg static framework.
