If you want to use a file selected using `Storage Access Framework (SAF)` with `MobileFFmpeg`, you can use the following method to convert a `Uri` to a file path defined with pipe protocol. 

Files defined with pipe protocol can be used for both input and output files. But some file formats require the output to be seekable, so pipe protocol will fail with them.

```
String safUriToFFmpegPath(final Uri uri) {
    try {
        ParcelFileDescriptor parcelFileDescriptor = getContentResolver().openFileDescriptor(uri, "r");
        return String.format(Locale.getDefault(), "pipe:%d", parcelFileDescriptor.getFd());
    } catch (FileNotFoundException e) {
        return "";
    }
}
```
