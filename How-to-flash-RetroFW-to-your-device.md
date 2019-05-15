1. Go to the official [RetroFW GitHub page](https://github.com/retrofw/firmware) and download
the latest release.

1. Extract the RetroFW.zip to your PC. It will unpack the RetroFW.img, kernel folder and some **.bat** patcher scripts.

1. Patch the RetroFW.img running the .bat file that matches your device type. This process is fast and should just blink a black screen in your PC.
*Linux and Mac users: The .bat files doubles as shell script. Just open a terminal and run `sh name-of-the-bat.bat` and it will patch the RetroFW.img*

1. After you patch it for your device, write the RetroFW.img to the internal SD card using the tool of your choice (e.g.: Etcher, Win32DiskImager, dd, etc..)

1. Boot the device once to assure it is patched correctly. It will show the RetroFW boot logo and will resize automatically the partition directly on device (it may take some time depending on your SD card size).

1. Now you can [download](https://github.com/retrofw/firmware#supported-ipk) and [install some .ipk packages](https://github.com/retrofw/firmware/wiki/How-to-install-.ipk-packages)