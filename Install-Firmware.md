These instructions will help you install the **RetroFW** custom firmware on a JZ4760 device like the **RS-97**, **LDK**, or **RG-300**.

## 1. Download the firmware

Visit the [release page](https://github.com/retrofw/firmware/releases) to obtain the latest RetroFW download. Extract the ZIP file to a convenient location.

## 2. Prepare for your device

Inside the `RetroFW` folder is a number of `.bat` files. Identify the the correct file for your system. e.g. **RetroGame_X.bat** where **X** is your console version. RS-97 consoles use the board revision printed on the motherboard. LDK systems are identified by the form factor of the system. RG-300 units are identified by whether the screen is bright or dim.

![retrofw-setup-2a](https://user-images.githubusercontent.com/16083854/58357739-fa62c480-7e49-11e9-9491-31e5c6d5bf82.jpg)
![retrofw-setup-2b](https://user-images.githubusercontent.com/16083854/58357740-fa62c480-7e49-11e9-9dab-8c247c62356a.png)

### Windows

Double click the correct batch file name from Windows Explorer. Don't worry if the window appears and disappears suddenly. The file will run very quickly. 

### Linux/Mac

Open a command-line terminal and type `sh <batch file name>.bat` for the console you've identified.

## 3. Write the Image to your SD Card

Finally you need to write the software in the SD, you can download [Win32DiskImager](https://sourceforge.net/projects/win32diskimager) if you are on Windows. [Etcher](https://www.balena.io/etcher/) is recommended if you are on Mac or Linux. 

Open the program and search/select the **RetroFW.img** image file. Select the drive letter for your SD card and press **Write**.

![retrofw-setup-3a](https://user-images.githubusercontent.com/16083854/58357741-fa62c480-7e49-11e9-852d-f3b617c41ae6.png)

After the write is complete, your OS may prompt you to format the card. This is because it does not recognize the data on the card. Just click "Cancel" and remove the card from your SD Card reader.

## 4) Finish Setup

Plug the SD card into your console's **internal** SD reader. The first boot will attempt to expand the filesystem to use all the space on the card. This may take a few minutes. The expanded size will be shown on the next and your system will be ready to use.

![retrofw-setup-4](https://user-images.githubusercontent.com/16083854/58357742-fa62c480-7e49-11e9-8203-0f5ecfddbac3.jpg)

--

* Download apps and emulators [here](https://github.com/retrofw/firmware#Resources)
* Instructions for installing software is [here](https://github.com/retrofw/firmware/wiki/Install-Emulators-and-Apps).