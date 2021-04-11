Welcome to the FreeHiCLite wiki!

FQA:

Install packages error:

Make sure libcurl.pc is in PKG_CONFIG_PATH

Search the following paths:

```
/usr/lib/x86_64-linux-gnu/pkgconfig
/usr/lib/pkgconfig
/usr/local/lib/pkgconfig
```

Try this:

R CMD INSTALL --configure-vars='LIB_DIR=/usr/lib/x86_64-linux-gnu/pkgconfig' FreeHiCLite