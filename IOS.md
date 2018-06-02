MobileFFmpeg build process for IOS platform includes two phases.

- **The First phase** compiles FFmpeg, MobileFFmpeg and external libraries using `Autotools`. In the end, compiled libraries are stored under the `prebuilt` folder.

- **The Second phase** builds dynamic universal (fat) libraries and MobileFFmpeg dynamic framework.