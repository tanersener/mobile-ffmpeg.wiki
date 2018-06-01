There are two build scripts in the root project directory: `android.sh` for Android and `ios.sh` for IOS.

First install the prerequisites, then use these scripts to compile MobileFFmpeg for each platform. For Android you will also need to set `ANDROID_NDK_ROOT` environment variable. After a successful build, compiled FFmpeg and MobileFFmpeg libraries can be found under the `prebuilt` directory.

Both `android.sh` and `ios.sh` can be customized to override default settings. [android.sh](https://github.com/tanersener/mobile-ffmpeg/wiki/android.sh) and [ios.sh](https://github.com/tanersener/mobile-ffmpeg/wiki/ios.sh) pages include details of all available build options.

##### Android
>export ANDROID_NDK_ROOT=\<Android NDK Path\><br>
>./android.sh

##### IOS
>./ios.sh
