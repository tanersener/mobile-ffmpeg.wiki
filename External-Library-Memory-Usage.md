Below you can see memory usage statistics for external libraries, based on commands defined in `IOS` test-app running `MobileFFmpeg v2.1` on `x86-64` IOS Simulator.

#### `video tab`
No memory leaks for `mpeg4`, `x264`, `xvid`, `vp8`, `vp9`, `aom`, `kvazaar`, `theora` and `hap`. `x265` leaks shown in `x265-leaks` screenshot below

##### `x265-leaks`
<img width="606" alt="video_x265" src="https://user-images.githubusercontent.com/10158439/45208486-5e7d3280-b293-11e8-8a90-620c8941efe9.png">

#### `https tab`
No memory leaks for `gmp`, `gnutls`

#### `audio tab`
No memory leaks for `amr`, `ilbc`, `mp3 (liblame)`, `mp3 (libshine)`, `opus`, `soxr`, `speex`, `vorbis`, `wavpack`

#### subtitle tab
No memory leaks for `fontconfig`, `freetype`, `fribidi`, `libiconv`

#### `vid.stab tab`
`libvid.stab` leaks shown in `libvid.stab-leaks` screenshot below

##### `libvid.stab-leaks`
<img width="603" alt="vidstab_tab" src="https://user-images.githubusercontent.com/10158439/45208524-72289900-b293-11e8-8e8c-45289556f48f.png">