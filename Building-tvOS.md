MobileFFmpeg build process for tvOS platform includes two phases.

- **The first phase** compiles FFmpeg, MobileFFmpeg and enabled external libraries using `Autotools` and/or `CMake`. 

  - To compile assembly files on `arm` architectures [libav gas-preprocessor](https://raw.githubusercontent.com/libav/gas-preprocessor/master/gas-preprocessor.pl) is downloaded and used during the build.

- **The second phase** builds MobileFFmpeg static frameworks and universal (fat) static libraries.

When compilation ends, all output libraries are stored under the `prebuilt` folder. 