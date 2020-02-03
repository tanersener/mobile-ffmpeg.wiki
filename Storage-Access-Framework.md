If you want to use a file selected using `Storage Access Framework (SAF)` with `MobileFFmpeg` you can use the following method to convert a `Uri` to an input file path.

```
String safUriToInputPath(final Uri uri) {
    try {
        ParcelFileDescriptor parcelFileDescriptor = getContentResolver().openFileDescriptor(uri, "r");
        return String.format(Locale.getDefault(), "pipe:%d", parcelFileDescriptor.getFd());
    } catch (FileNotFoundException e) {
        return "";
    }
}
```
