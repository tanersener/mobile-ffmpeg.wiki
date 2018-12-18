There are two options to use `mobile-ffmpeg` frameworks in a project. 

The first and official way is to use `Cocoapods`. Adding `mobile-ffmpeg` dependency to the project `Podfile` and running `pod install` is enough to complete the installation. `Cocoapods` will download necessary libraries and update project files for you.

If `Cocoapods` is not available or it is not possible to use `Cocoapods` on your project, then you can install `IOS` frameworks yourself by applying the following steps.

<br/>

**1.** Download an `IOS framework` package from [Releases](https://github.com/tanersener/mobile-ffmpeg/releases) page. `IOS framework` releases are files ending with `ios-framework` postfix, e.g., `mobile-ffmpeg-min-3.1-ios-framework.zip`.

<br/>

**2.** Extract zip package in a temporary location and copy all frameworks (directories with `.framework` extension) into your project folder.

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v3.x/docs/assets/ios-frameworks/2.png" width="400">
<p>
<br/>

**3.** Open your project in `Xcode` and drag & drop all frameworks from Finder's project folder into your project window inside `Xcode`.

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v3.x/docs/assets/ios-frameworks/3.png" width="250">
<p>
<br/>

**4.** Go to `Embed Frameworks` section under `Build Phases` tab. Click `Add items` button and add all `mobile-ffmpeg` frameworks.

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v3.x/docs/assets/ios-frameworks/4.png" width="500">
<p>
<br/>

**5.** (Only required to submit your application to `AppStore`) Select `Build Phases` section and add a `New Run Script Phase` as the last phase. Put the following lines inside the run script.

```
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libswresample.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libavfilter.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libavformat.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libavutil.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libswscale.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libavdevice.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/libavcodec.framework/strip-frameworks.sh"
bash "$BUILT_PRODUCTS_DIR/$FRAMEWORKS_FOLDER_PATH/mobileffmpeg.framework/strip-frameworks.sh"
```

<img src="https://github.com/tanersener/mobile-ffmpeg/blob/dev-v3.x/docs/assets/ios-frameworks/5.png" width="800">