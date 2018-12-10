### 1. Android
`MobileFFmpeg` does not support accessing Android camera. 
- `v2.2`, `v3.0` and `v3.1` releases include `video4linux2` support but included implementation fails to detect Android capture devices. 
- `android_camera` input device which requires API level 24+ is another option to access Android capture devices. It is not enabled since it supports only `HAL 3.0` devices where there are many vendors which still use `HAL 1.0` implementation.

### 2. IOS
Since [v3.0](https://github.com/tanersener/mobile-ffmpeg/releases/tag/v3.0) it is possible to access built-in camera and microphone on IOS using AVFoundation input device. 

- Before capturing a device, first you need to define and provide the following keys in your application's `Info.plist` file.

  `Privacy - Camera Usage Description`

  `Privacy - Microphone Usage Description`

- Then list available input devices by running this command

  `-f avfoundation -list_devices true -i \"\"`

  ```
  AVFoundation video devices:
  [0] Back Camera
  [1] Front Camera
  AVFoundation audio devices:
  [0] iPhone Microphone
  ```

- Record video and audio into a file with this command

  `-f avfoundation -r 30 -video_size 1280x720 -pixel_format bgr0 -i 0:0 -vcodec h264_videotoolbox -vsync 2 -f h264 -t 00:00:05 <record file path>`

- Refer to [AVFoundation input device documentation](https://ffmpeg.org/ffmpeg-devices.html#avfoundation) for all available options of AVFoundation input device.