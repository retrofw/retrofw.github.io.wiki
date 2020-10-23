# Configuring a Toolchain for RetroFW Development

A step-by-step guide

## Create a Virtual Machine

Download and install VirtualBox from [https://www.virtualbox.org/](https://www.virtualbox.org/)

Create a new virtual machine of type “Ubuntu”. The machine doesn’t need much memory or CPU, so feel free to leave the defaults for those.

![alt_text](https://lh6.googleusercontent.com/e-NLpSlk2q2lUKAlJ7qwpkMdnlu9rfE2XeUGhzko3878l7YZ-cmn0xM-cMsIcjysQ10lXRpXatGWxFbvoaLkw-XoXQxBmGj2-T3_rG0AB2OkfhPeu_GYoUYJ0CEx9EDe8xPMZyQU=s640 "image_tooltip")

![alt_text](https://lh5.googleusercontent.com/u47NB26rxccMjpjwHW_-sLdrHAws8GsqW9GEFjsYyfzb4JoTG3S7VxKLo0z8Zy7kNrr98yeY-MXT6_whBu7nZUk9coRUulET0HFkYjpWPCu3Ypq9gbYeIyZqk95Q5w0t5A86A4ae=s640 "image_tooltip")

Add a new hard drive that’s dynamically allocated of 32GB or larger. Dynamic allocation ensures that the drive will only take what it’s actually using.

![alt_text](https://lh6.googleusercontent.com/KxYOUEkQQ5hlQuche1F5E46l3ZZibAiG6NhmWERvlSix0ipiuXaiCqyg32sW57hRnzMNMNWqNTW5rb3KBGLepc0eNBB3wn7QmxlMVbb0lvIxW0dnbgCRfmXitar3cXuMdQeBS6Nv=s640 "image_tooltip")

![alt_text](https://lh3.googleusercontent.com/GHKdu0trO8Wds1zJMmc9n9MbEk66pCKdN6ZorvVF1mzC2AkhdrtzRQYiGEi0Q0gS4N1roW-JABmT8z-cjjPZL_FMZfOQYDXSOt8KbKxloUsNuPz4qnqoqkK-wEbna3lXBUy49U5G=s640 "image_tooltip")

![alt_text](https://lh3.googleusercontent.com/On9Xfbyc3ejxFRUAn3RnwUubu_IkIi12bTMCg1T8Pocbf8U2knxAaAVX79c2oZW6-UZ8r93tuauCt13kTRBBhWBQPa72q7XWiMrCfbGfo5T5Y-wH-xZdP7IhwD0mHDRhOWQuvrvB=s640 "image_tooltip")

## Install Ubuntu

Download **mini.iso** from [http://archive.ubuntu.com/ubuntu/dists/cosmic-updates/main/installer-amd64/current/images/netboot/](http://archive.ubuntu.com/ubuntu/dists/cosmic-updates/main/installer-amd64/current/images/netboot/)

Set **mini.iso** as the CD-ROM drive for your virtual machine and then boot the machine.

![alt_text](https://lh3.googleusercontent.com/Z7UbUbxAHnfNcTLU-P0MY7CrrCH4tAgQwyF6Ltn_t6cOa-77jCe4smhxBR2L8FW2JjMpflhk_JeMZo7_GW3CNWLUI1iLsaAUb1ErH9qQ8H782p6D2VXS-uaOPb8rjP16QplJa0jQ=s640 "image_tooltip")

Select **Install** from the options once booted.

![alt_text](https://lh4.googleusercontent.com/npp3eeygDRQovFi13aVe5uMeekoxCKrKg7-Z518bnQHgJAVX107RET-6hNhKrLOkJD21lxK431bJYYzPeaDPM14McyvcYXeQr3IT3eNedELzRMdFGYie9-mhqFUoa6uE7jG9EyKT=s640 "image_tooltip")

Select your language and location. (e.g. “English” and “United States”) Keyboard detection can then setup your keyboard. (e.g. Mine detects as “us:intl”)

The hostname can be left as “ubuntu”. Then select the nearest country to pull the OS components from. The close the geographical location, the faster the download will go. Most people won’t need to enter proxy information, so skip that step if you don’t know what it is.

Create a user that you will log in with. For example, I created a user with the name “Dev User”, a username of “devuser”, and a password of “password.

![alt_text](https://lh5.googleusercontent.com/-eG-QntAVOPTzaTINBqDMvBiw9JeiLI8XgHKKrKUzu_vQtmuG9Jn_uxz4U3UyXRRCrbyoKs8TTqQnt-pIhk-Chyts7XdLGKl65z-8WnHqDhvapeKqvKBvyNgEf6OyqzhjK2xyWLk=s640 "image_tooltip")

![alt_text](https://lh6.googleusercontent.com/SVgxDHmOW2Px7HFt2BMBkaE0331huuGZJsgfXw1tdPHVv4BNZ-rKHElyZXMTeZObR6WYIEc0o8vT2508uuCLuy8nq9HEUbiBpF5Yw8Zj7RDyqpy2oynblxjrQPFsh0TqXoyvvDlW=s640 "image_tooltip")

![alt_text](https://lh3.googleusercontent.com/yb3H2VoPsqRqbBC7YkgP-swoNjtPf_gIw2wgjyjguxh9UWX3wjMMirn7vQAa9oz9KnOrqsKLMBJtB9O6UoxbPueRIhzLZ8zb1djSCTCdS43eRbUTTgt-T0LjKMxNy9FLSTObCllx=s640 "image_tooltip")

At this point the system will be installed to the Virtual Machine’s hard drive. This will take a few minutes, so go grab a cup of coffee/tea.

The installer will then prompt you if you want automatic updates. I personally disable this, but it’s up to you what you choose.

You will then be offered the opportunity to install a desktop and other software features. We’re not going to need a GUI on the VM, so leave all the options blank and continue.

![alt_text](https://lh5.googleusercontent.com/OESvIdWu6SWXAHDF_ga9y4rObnKWumprSmm9jgVsW4K5zL8mp4MkQ1nUxWNM4KPvjo17UMktocoDAULBOh_0k_KtdfM1dq5mc1zQCSoUsts3pQU7C0XCdxoU7jxG1Z9j_6IFvISe=s640 "image_tooltip")

Install the GRUB bootloader to the master boot record. (i.e. select “Yes”) At this point the installer is complete and ready to reboot the system. Eject the mini.iso image from the Optical Drive and continue.

![alt_text](https://lh4.googleusercontent.com/b0TNgOw1LYNCUUT2PyJ2GZZWntT5wYkph_ad8XON2d_QIyRIvpbVsW0xluy2CRtwhCeffzNM2njDAM8kYlom5xOiHCLp68q0pU1Do0EOkLb7lIFcjqW-kL46-K3EjdZDea5KFLyq=s640 "image_tooltip")

## Configure Ubuntu for Development

Guest additions

```sh
sudo apt-get install virtualbox-guest-additions-iso
sudo mount /usr/share/virtualbox/VBoxGuestAdditions.iso /media
cd /media
sudo sh ./VBoxLinuxAdditions.run
```

Shared folders

Create a local development directory. For example, `c:\Development` on Windows or `/Users/<username>/Development` on Mac.

```sh
sudo mkdir /opt/rs97apps
sudo mount -t vboxsf Development /opt/rs97apps
```

Install compiler dependencies

```sh
sudo apt-get install build-essential libncurses5 libncurses5-dev git python unzip bc squashfs-tools
```

## BuildRoot

BuildRoot is an easy to use solution designed to create Linux distributions and cross-compiler toolchains for embedded development. The **RetroFW** project uses buildroot as a common solution so that all developers can quickly and easily begin software development.

This step is a lot easier as root, so let’s start by using sudo.

```sh
sudo su -l
```

We will now enter the /opt directory to pull down the buildroot tools.

```sh
cd /opt
```

The following commands will download version **2018.02.9** of buildroot from [https://buildroot.org/downloads/buildroot-2018.02.9.tar.gz](https://buildroot.org/downloads/buildroot-2018.02.9.tar.gz) and extract it into `/opt`.

```sh
wget https://buildroot.org/downloads/buildroot-2018.02.9.tar.gz
tar -xzvf buildroot-2018.02.9.tar.gz
```

Tip: If you visit the buildroot website you may notice that there is a newer version available. Do not attempt to upgrade! Toolchains are very sensitive to the version used and should only be upgraded at the direction of the kernel developers.

We are now ready to configure buildroot for RS-97 development. Thankfully, a very nice interface is provided for this purpose.

```sh
cd buildroot-2018.02.9
make menuconfig
```

Set the following options in the buildroot interface.

**Target Options**

*   Target Architecture - MIPS (little endian)
*   Disable soft-float

**Toolchain**

*   C library (uClibc-ng)
*   Enable WCHAR support
*   Enable C++ support

**Target Packages**

*   Graphic libraries and applications (graphic/text)
*   SDL
*   SDL_gfx
*   SDL_image
*   SDL_mixer
*   SDL_net
*   SDL_sound
*   SDL_TTF

**Tip:** You can always come back and adjust the buildtools configuration for new software. Only software affected by the change will be rebuilt.

Exit the menu system and save the configuration when prompted. We are now ready to run `make` on the project.

```sh
export FORCE_UNSAFE_CONFIGURE=1
make
```

**Tip:** This step can take a very long time. Make sure your computer is plugged into the wall and not running on battery. Many developers leave this process to run overnight.

The following commands will install our new toolchain into a common location.

```sh
mkdir /opt/rs97tools
cp -R /opt/buildroot-2018.02.9/output/host/* /opt/rs97tools/
```

We now have a toolchain that we can use to develop RS-97 software. The final step is to add the tools to our path.

```sh
pico /etc/profile.d/rs97tools.sh
```

(Feel free to use `vi` instead of `pico` if you are more familiar with that editor.)

Type the following text into the editor and the hit CTRL+X to quit and save:

```
export PATH=/opt/rs97tools/mipsel-buildroot-linux-uclibc/sysroot/usr/bin:$PATH
export PATH=/opt/rs97tools/bin:$PATH
```

If you log out and log back in you should now be able to run the compiler to verify that the tools are successfully installed.

```sh
mipsel-linux-gcc
```

![alt_text](https://lh5.googleusercontent.com/IIVCZXwX6pFeo_Js2ZdVTBrX_PLoQyScNCGY2iFYSSs9FNQhLYsesSfIX1mbuNoh20o_3lut2TVMMSGbgU85k-cV9pMaOCT7cOS1K_qn8yKI2wEb30DoaUbAWMq33o0pJCu7DBvf=s640 "image_tooltip")

We should also be able to run sdl-config to verify that our SDL installation is functioning:

```sh
sdl-config --libs
```

![alt_text](https://lh6.googleusercontent.com/4x2yNbxpFBIt9sYx2suJGdCM-1lS1PCv6qEwcIPpCEA2FXTy7wZFSjDXI_CYao76UHPfEQ7gkg7UvxaX4aIy15ZKKLsEBNVwNynQzFny7KP7w4iD3n0S_C959fCcSe-bbTr3n3Va=s640 "image_tooltip")

Finally, we can test building an RS-97 project by pulling Dingux Commander and building it:

```sh
cd /opt/rs97apps/
git clone https://github.com/jbanes/rs97-commander
cd rs97-commander
make
```

If everything goes well, you should now have a `commander.ipk` file in the `bin` subdirectory that you can install and test on your RS-97.

![alt_text](https://lh6.googleusercontent.com/_vPecmrQvg0Z1HgDQQPSEj5qCktylTuLCenh8R4lFeXkSu26somz8bwlOMrPBj0lXRzWykyilgu1nvoveVJ9BQPozzI1FcFxKtjyY8GMWsdfd4ovt77FPSwLPDZobinT_dTtIJWH=s640 "image_tooltip")

**Tip:** Remember that the `rs97-commander` directory is accessible on your Windows or Mac machine. This is because we used a shared folder that locates everything under `/opt/rs97apps` in your host machine’s development directory.


## Netbeans

When I sat down to begin developing code for the RS-97, I did some research on what the best solution was for a C/C++ IDE that can be used with Linux code. Surprisingly, the resounding answer was Netbeans, a Java IDE that I already used on a daily basis!

As it turns out, when Sun acquired Forte back in the day, Forte was working on an ideal IDE environment that could be repurposed for numerous languages and toolsets. This environment was initially used for their Forte4J product (what eventually became Netbeans) and was ultimately forked after the Sun acquisition to create the Sun Development Studio for C/C++.

Given the common codebase, Sun merged Development Studio and Netbeans back into a single interface that could do everything. Thus we’re left with a top-notch tool that can support our C/C++ development just as well as Java development.

To complete this installation we’ll need two pieces. A Java Development Kit / Runtime capable of running Netbeans and the Netbeans IDE itself.

Obtain a Java Development Kit (JDK) from [https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html)  or [https://adoptopenjdk.net/](https://adoptopenjdk.net/) in order to run Netbeans.

Visit [https://netbeans.org/downloads/8.2/](https://netbeans.org/downloads/8.2/) and download either the **C/C++** or **All** package.

![alt_text](https://lh3.googleusercontent.com/pQHIyJoLqpj7dgk2QwgwnHIVkiCVzDjftxZKf1gNXSMSxSvTRLzfA-XJZ7kVkgJpZ-YElhWYW_toC2F7wXy_xaDnWauqdti13VhSQgti9svKAuORTCd8jukQguEZAe3pAOw-1JM8=s640 "image_tooltip")

Install the Java SDK and then install Netbeans. Once you launch Netbeans we can use our previous `rs97-commander` project as an example for how to setup a project for editing.

Click on “File” and click “New Project”. Select the category _C/C++_ and the project type of _C/C++ project with existing sources_ then click _Next >_. Select the `rs97-commander` directory and click _Finish_. You should now be able to edit the code for the project.

Please note that while the IDE can help with code completion and error checking, it is not possible to build RS-97 software from the IDE in this configuration. You still need to switch to the Virtual Machine window and type `make` to build the software.

**TODO:** This section can be improved by adding instructions for integrating builds into Netbeans via SSH.


## Makefile suggestions

So you just pulled down the code for an awesome RS-97 project that you want to help maintain. You excitedly type `make` and wait for binaries to pop out the other end of your awesome toolchain. Commands start appearing on the screen and…

...the build breaks. Damn.

So you do what any good programmer would do. You open the `Makefile` to see what the problem might be. Almost right away you see hard-coded toolchain paths, incorrect compiler references, random attempts to link libraries, etc. Looks like the last guy got as far as compiling the code on his machine, but not so far as to make it portable.

You have your work cut out for you. Luckily, I’m here to help you sort it all out.

### Setting the right compiler / linker

The first thing to understand about a cross-compiling toolchain is that your tools will carry a prefix to prevent confusion with the host platform. So rather than using `cc`, you’re going to want to use `mipsel-linux-cc` instead. In fact, you’ll want to do this with all the tools. For example:

```
g++     ->   mipsel-linux-g++
ld      ->   mipsel-linux-ld
as      ->   mipsel-linux-as
strip   ->   mipsel-linux-strip
ranlib  ->   mipsel-linux-ranlib
```

To support this you could modify all the references to these tools to the cross-compiler version. However, this would not be very portable or future-proof. Instead, you should change all the locations where you have a direct reference like this:

```make
cc -o file.o file.c
```

...to use a variable like this:

```make
$(CC) -o file.o file.c
```

You can then define that variable at the top of your `Makefile` like this:

```make
CC = mipsel-linux-cc
```

That works, but it still gets a bit unwieldy when we define multiple tools. For example:

```make
AS = mipsel-linux-as
CC = mipsel-linux-cc
CXX = mipsel-linux-g++
LD = mipsel-linux-ld
```

This can be further improved by separating the architecture prefix into a single variable:

```make
ARCH = mipsel-linux-
AS = $(ARCH)as
CC = $(ARCH)cc
CXX = $(ARCH)g++
LD = $(ARCH)ld
```

Now if the architecture changes only a single reference needs to be updated.

### Detecting Include and Library paths

When it comes to where a build toolchain is located on a system, there is unfortunately no standard directory structure that can be used. This can make it difficult to create a portable `Makefile` that knows where to look for includes and libraries.

One solution is to simply hardcode the paths into the `Makefile`. While quick and generally easy to accomplish, this solution renders the `Makefile` forever tied to the machine of the person who made it. Collaborative efforts may even be stunted or outright stopped as programmers fight over the paths used in the Makefile.

Another option is to use environment variables to expose the desired path. This is more portable. However, it leaves programmers new to the project at a disadvantage. If they don’t have the correct variables set they’ll be unable to compile your project and have very little clue as to why. More often than not this solution degenerates back to hardcoded paths.

A simpler method is to add the following two lines to your `Makefile`:

```make
SDL_CFLAGS  := $(shell sdl-config --cflags)
SDL_LIBS    := $(shell sdl-config --libs)
```

These lines will ask the sdl-config tool information about where the include and library directories are on the system. And since nearly everything is co-located in the buildroot installation, this will provide the necessary options to find all of the system libraries.

To use these variables, just add these options to your `CFLAGS` or `LDFLAGS` variables. If your project lacks variables for compiler and linker options, you can add them directly to the command like this:

```make
$(CC) $(SDL_CFLAGS) $(SDL_LIBS) -o file.o file.c
```

If you already have options like `-L`, `-I`, and `-lSDL` in your project, you can safely remove them at this point.

### Linking custom shared objects

One of the challenges of embedded systems is that libraries often can’t be installed at “common” locations like `/usr/lib`. While the directory may exist, the root filesystem tends to be read-only. The typical solution is to place the `.so` file alongside the executable binary. While this may work in some systems, you may find it to be problematic in RetroFW.

The good news is that there is a simple solution. Linux generally records fixed locations at which to look for libraries. We can set our install location at compile / linking time so that RetroFW can find it.

```make
-Wl,-rpath,"/home/retrofw/apps/myapp/"
```

Just change the path to match your install directory and include this option in your `CFLAGS`.

**Tip:** Creating an IPK package to distribute your application will ensure that the user installs the library to the correct location. See the IPK support section for more details.


## Autoconf suggestions

**TODO:** This section needs suggestions and recommendations from programmers familiar with GNU Autotools.

## Adding OPK support

OPK files are a new form of application packaging that provide users with a single, easy to install file that starts working as soon as the system is made aware of the package.

The OPK package is a self-contained file system that can hold any files the developer wishes to include. When executed, the file system is mounted to `/tmp/.opk` and the executable inside is run.

It’s important to keep in mind that OPK files are read-only. While OPKs are convenient for users, they put a heavier load on the application developer. The directory of your executable is not fixed and it is not possible to write to or update the application directory. Your software must store its settings in another location such as the user's home directory.

This also means that OPK files cannot change the system in any useful manner. If you absolutely must install software on to the system, consider using the IPK format instead.

### Contents of an OPK file

At a minimum an OPK file needs a `.desktop` file and an executable. The OS will scan for `.desktop` files that can be used by the OS. The file should be named `<variant>.<os>.desktop`. For RetroFW, most programs will have a file called `default.retrofw.desktop`. Here is the contents of a typical `.desktop` file:

```ini
[Desktop Entry]
Name=GnGeo
Comment=NeoGeo MVS/AES emulator
Exec=gngeo.dge
Terminal=false
Type=Game
StartupNotify=true
Icon=gngeo
Categories=emulators;
Version=20191130
X-OD-Manual=gngeo.man.txt
```

Note that the empty line at the end of the file is required. The name is what will be displayed under the icon for your game while the description will be shown when the user moves the cursor over the icon. The exec parameter points to the executable file.

Categories puts the program in different sections of GMenu. Typically this will be “emulators”, “emulators.systems”, and “games”. Each category should be separated by a semi-colon.

Only the name of the icon is required. The extension will be figured out by GMenu.

### Systems vs. Emulators

A cool new feature in RetroFW is a conceptual separation between emulators as a standalone piece of software and the games they run. Many emulators expose useful menus and interfaces that can only be accessed by launching the emulator without a game file. **DOSBox** for example, launches a full DOS command line when no file is passed in.

To ensure access to the emulator while simultaneously providing the ability to launch roms, you’ll need to include two or more `.desktop` files in your distribution.

For example, here is the GnGeo `neogeo.retrofw.desktop` file: \

```ini
[Desktop Entry]
Name=NeoGeo
Comment=NeoGeo MVS/AES emulator
Exec=gngeo.dge
Terminal=false
Type=Game
StartupNotify=true
Icon=neogeo
Categories=emulators.systems;
Version=20191130
X-OD-Manual=gngeo.man.txt
X-OD-Selector=/home/retrofw/roms/neogeo
X-OD-Filter=.zip,.bin,.gno
X-OD-Alias=aliases.txt
```

The primary differences are in the addition of the `X-OD-Selector` attribute to activate the file selector and set a default directory, the `X-OD-Filter` attribute to filter the file selector by file types, and `X-OD-Alias` to provide an aliases file.

### Creating your own OPK files

To construct an OPK file, just put all your files into a single directory. Commonly a directory named “opkg” would be used to stage the files for the OPK file. For example, here is the directory for GnGeo:

```
alias.txt
default.retrofw.desktop
gngeo.dge
gngeo.man.txt
gngeo.png
neogeo.png
neogeo.retrofw.desktop
roms/
```

The following command is then used to create the OPK package:

```sh
mksquashfs opkg gngeo.opk -noappend -no-xattrs
```

The “no-append” option tells mksquashfs to create the file from scratch rather than modifying the existing file. The “no-xattrs” method prevents extra filesystem attributes from being recorded.

### Fat Binaries

A key advantage of the OPK format is that the `.desktop` files can be customized by operating system. Thus versions of the program for multiple systems can be combined into a single, cross-platform package.

The most common system in use that also supports OPK files is OpenDingux. These systems use “gcw0” to identify compatible programs. Here is an example `default.gcw0.desktop` file from GnGeo:

```ini
[Desktop Entry]
Name=GnGeo
Comment=NeoGeo MVS/AES emulator
Exec=gngeo.mips
Terminal=false
Type=Game
StartupNotify=true
Icon=gngeo32
Categories=emulators;
Version=20191130
X-OD-Manual=gngeo.man.txt
X-OD-NeedsDownscaling=true
```

Note that RetroFW programs typically use a `.dge` extension for their executable files while OpenDingux uses `.mips`.

## Adding IPK support

One of the new features of RetroFW is the ability to install third-party software using a built-in packaging system. This is a massive improvement over previous firmwares which required the user to either have the technical understanding to install software manually or wait for the next release of the firmware. Which would then require a wipe and reload to flash the new firmware.

RetroFW uses the OPKG format. OPKG takes care of installing and uninstalling files from packages, even going as far as to remove previous files before installing new files and completely replacing other software packages if you instruct it to do so. The package extension of `.ipk` is due to OPKG being a fork of the older IPKG system.

### Contents of an IPK file

At its core an IPK file is just an AR archive that stitches together three files. Two compressed tars and one meta-data file.

![drawing](https://docs.google.com/drawings/d/s_sFG_jk2VlrygJZz8rmgQw/image?parent=e/2PACX-1vQZ0lN5xNP7pwa8fHZN9o_RTeKUgaha0dM4dZGTv58tcdfcQpMWUM13PsrvNoZFiEqGGCyov3qo0FuY&rev=1&h=188&w=624&ac=1)

`debian-binary `- This file is nothing more than a version maker and always contains exactly four bytes: “`2.0<newline>`”.

`control.tar.gz` - This file contains instructions for the packaging system about what this package is and how to install it. Usually this archive only contains a `control` file, but it sometimes contain a `postinst` script..

`control.tar.gz / control` - The contents file is a set of properties about the package. It provides the package with a name, an author, a version number, and optionally dependencies and packages it should replace.

Here’s an example contents file from our rs-97-commander example:

```
Package: DinguxCommander
Version: 20190202
Description: Commander file management tool
Section: apps
Priority: optional
Maintainer: jbanes
Architecture: mipsel
Homepage: https://github.com/jbanes/rs97-commander
Depends:
Source: https://github.com/jbanes/rs97-commander
```

`control.tar.gz / postinst` (optional) - This is a shell script that will be run after the software has been installed. It is not required but can be useful for, say, creating a default roms directory for the system your emulator supports.

`control.tar.gz / conffiles` (optional) - This is a list of files that can be changed by the end user. If OPKG detects that one of these files has been modified it will avoid overwriting the user’s changes. This is not only useful for deploying default configuration files, but is also a great way to leave user changes to `.lnk` files intact. Here’s what the file would look like in the `rs97-commander` project:

```
home/retrofw/apps/gmenu2x/sections/applications/commander.lnk
```

`data.tar.gz` - This contains the software to install. Note that software should always be installed under `/home/retrofw` as the rest of the filesystem is read-only. The contents of this tarball are relative to the root of the filesystem. For example, here is the contents of our `rs97-commander` example:

```
home/retrofw/apps/commander/commander.dge
home/retrofw/apps/commander/commander.png
home/retrofw/apps/commander/res/up.png
home/retrofw/apps/commander/res/file.png
home/retrofw/apps/commander/res/background.png
home/retrofw/apps/commander/res/folder.png
home/retrofw/apps/commander/res/Fiery_Turk.ttf
home/retrofw/apps/commander/res/wy_scorpio.ttf
home/retrofw/apps/gmenu2x/sections/applications/commander.lnk
```

Key rules to pay attention to:

* The executable file should have the `.dge` extension
* The icon for the application should be a `.png` file of the same name
* A manual can be installed by including a text file called `<name>.man.txt`
* Include one or more `.lnk` file so your application shows up in the main menu

The `.lnk` files are explained in the **Systems vs. Emulators** section.

**Tip:** Integrating IPK files into your development process makes testing much easier. The OPKG system will automatically clean up old files meaning that you don’t have to worry about renaming files, deleting old files, or any other maintenance that might break your program.

Additional features like `preinst`, `prerm`, and `postrm` are described in detail in the following documentation: [Construct ipk packages (for developers)](http://buffalo.nas-central.org/wiki/Construct_ipkg_packages_(for_developers)#CONTROL.2Fconffiles_file_.28optional.29)

### Systems vs. Emulators

A cool new feature in RetroFW is a conceptual separation between emulators as a standalone piece of software and the games they run. Many emulators expose useful menus and interfaces that can only be accessed by launching the emulator without a game file. **DOSBox** for example, launches a full DOS command line when no file is passed in.

To ensure access to the emulator while simultaneously providing the ability to launch roms, you’ll need to include two or more `.lnk` files in your distribution.

Let’s look at the **DOSBox** `.lnk` files for an example. The distribution contains the following two files:

```
home/retrofw/apps/gmenu2x/sections/emulators/dosbox.lnk
home/retrofw/apps/gmenu2x/sections/systems/dos.dosbox.lnk
```

Note that the first file is listed under the `emulators` section and matches the name of the executable. The second file has a prefix that’s related to the types of files it supports. In this case all files for DOS are in a single `.lnk` file.

In the example case where we had an emulator that supported both **Game Gear** and **Sega Master System** roms, we might have a `gg.emuname.lnk` file and an `sms.emuname.lnk` file. The user would be presented with two separate options with different filters to help them find their roms. They could potentially even have separate icons, default directories, and box art settings.

Getting back to our **DOSBox** example, let’s look at the emulator’s `.lnk` file.

```ini
title=DOSBox
description=Classic PC DOS Emulator
exec=/home/retrofw/emus/dosbox/dosbox.dge
clock=600
```

The **title** is what will be displayed under the icon on the menu screen while **description** is longer, more descriptive text that will be displayed when the user seeks more information on the icon.

The **exec** property is the executable that should be run when the link is selected by the user. You can optionally set the CPU speed with the **clock** property. It is only recommended that you set an explicit clock for more intensive emulators. The default clock is 528MHz. The clock you set should not exceed 600MHz. Since higher clock rates use more power, you can increase battery life by _lowering_ the clock for your program.

![alt_text](https://lh5.googleusercontent.com/nzbZw_t6-rt3HMxxP7Pq0cLOiQJByKFvz6AhTpoK0wuZ-kVgKTqDRwVmlqun_Q9IRX9qsmZXxmHEBIYGvfzk68pJs75nwahhYbq3vZP5xnAX8ASQYyX7JUx59sqNRuOweHO42Tp9 "image_tooltip")
![alt_text](https://lh3.googleusercontent.com/tj7WOEkj4d5uLGwwtIGllA-Xv3mpkhf4HdJ3mReIbVvQUCOvbQfbSOE95Ihs9ceM4pp50V4Av7XjQpy3hPsmlX5KiKWpS3_1ZCzCbkT4gLiFkd9P7scwGV6I2_pIwoFd4x7qf8mJ "image_tooltip")

Now let’s look at the system `.lnk` file.

```ini
title=DOS
description=DOSBox Emulator
icon=/home/retrofw/emus/dosbox/dos.png
exec=/home/retrofw/emus/dosbox/dosbox.dge
selectordir=/home/retrofw/roms/dosbox
selectorfilter=.exe,.bat,.com
clock=600
```

This is very similar to the emulator `.lnk` file. Which shouldn’t be surprising. The key difference is the addition of the **selectordir** and **selectorfilter** properties. These properties change which icon is being used and activate the file selector that prompts the user to choose which file to pass to the emulator.

The **selectordir** property sets the directory that the file chooser will start in. Generally this should be set to a directory under `/home/retrofw/roms/`. If the directory does not exist, the file chooser will start at `/home/retrofw` instead.

The **selectorfilter** property controls what files or file extensions will be visible in the file chooser. You generally want to set this to extensions that your emulator or application supports. In this example, DOSBox supports **.exe**, **.bat**, and **.com** files.

In addition, the **icon** property overrides the default **DOSBox** icon with an icon that better identifies _what_ is being emulated. In this case, DOS programs.

![alt_text](https://lh6.googleusercontent.com/7Lx0jH67MKjw4p5HvSwAkoVL9KP08__jPK22doIwFKqi_4_cdMgiJEOqfD_QZmZUQKaNOLF880foY0Fq2x7WCUDBMGBxYU7nJhS2ZBhXcZKLRWJcgqCyi1D9aOVJnb8AuyqGwYFq "image_tooltip")
![alt_text](https://lh4.googleusercontent.com/82MCyl8j1WSLvWRqZzpt2MQ_z1HE_0rICSdKqNST2xLYhO2hjpdSerMhgf-7mhXfxMq3PhY3G8Wg2TQmcJAbPm8XnJjsxNEA53uUmXQbOpymy_UB4f1ZTo2avea_WLvReATLbfkB "image_tooltip")

Hopefully this gives you a good idea how to configure the system to support your application or emulator. The `.lnk` file is actually quite configurable, so check out the complete documentation at [http://mtorromeo.github.io/gmenu2x/documentation/](http://mtorromeo.github.io/gmenu2x/documentation/) for more info.

### Creating your own IPK files

The easiest way to create an IPK file for your application or emulator is to integrate creation of the IPK into your build process. I typically add a script called `package` to the root of my project along with a directory called `ipkg`.

The `ipkg` directory will hold all of the files needed to create the `.ipk` file. The `package` script then pulls the compiled files into the hierarchy, assembles the tarballs and archive, then cleans up after itself.

Here’s an example `package` script from the [DOSBox project](https://github.com/jbanes/rs97-dosbox).

```sh
#!/bin/bash

# Copy executable and manual into the correct location for packaging
cp dosbox ipkg/home/retrofw/emus/dosbox/dosbox.dge
cp README ipkg/home/retrofw/emus/dosbox/dosbox.man.txt

cd ipkg

# Create the two tar files and then create an IPK archive
tar -czvf control.tar.gz control postinst
tar -czvf data.tar.gz home
ar rv dosbox.ipk control.tar.gz data.tar.gz debian-binary

cd ..

# Clean up after ourselves
mv ipkg/dosbox.ipk bin/
rm ipkg/control.tar.gz
rm ipkg/data.tar.gz
rm ipkg/home/retrofw/emus/dosbox/dosbox.dge
rm ipkg/home/retrofw/emus/dosbox/dosbox.man.txt
```

Here’s the `ipkg` directory structure that the script is working against:

```
ipkg/home/retrofw/emus/dosbox/dos.png
ipkg/home/retrofw/emus/dosbox/dosbox.png
ipkg/home/retrofw/apps/gmenu2x/sections/emulators/dosbox.lnk
ipkg/home/retrofw/apps/gmenu2x/sections/systems/dos.dosbox.lnk
ipkg/debian-binary
ipkg/postinst
ipkg/control
```

Creating a `.ipk` file is now as easy as calling `make` and then running `./package`. You can eliminate the extra step of calling the package script by integrating it into your `Makefile`. For example:

```
dosbox.ipk: dosbox.dge
	./package
```

## Supporting Game Controllers

Some devices supported by RetroFW (such as the RS-07 RetroArcade Mini) ship with external controllers that can be plugged into the device. These controllers look like this:

![alt_text](https://lh4.googleusercontent.com/_a8O2_TsckDeatTZeftSm_z5XlkSKyRFyBLP7PP2wzgaE_Yc9mPuS6gH6gk_SNjkV3c7eK594DK3kR-FDnp20ACy6dppzDcWje2J3dGvIFFl_5cMijcV530onHe5Ac_s5LBDtmvV "image_tooltip")

For the most part these are standard USB gamepads and can be polled via the SDL event framework. However, it’s worth noting that the built-in controls for the consoles all fire as keyboard events with KEYDOWN and KEYUP events. The controllers are slightly different as they fire as gamepads or “joysticks” in SDL terminology. This makes mapping the controls slightly more complex.

In addition, the gamepads that ship with these machines may have a different button mapping than most off-the-shelf pads. We will only deal with the included pads in this tutorial.

### Initialization

Before the gamepad(s) can be used, they need to be initialized in the SDL subsystem. Thankfully, this is a straightforward process. Your code needs to identify the number of joysticks available, then loop through, open, and enable each joystick in turn.

```cpp
u32 joystick_count = SDL_NumJoysticks();

if(joystick_count > 0)
{
    for(u32 i=0; i<joystick_count; i++) SDL_JoystickOpen(i);
    SDL_JoystickEventState(SDL_ENABLE);
}
```

### Buttons

Here is some example code showing how to read the gamepad buttons:

```cpp
SDL_Event event;
while(SDL_PollEvent(&event))
{
    switch(event.type)
    {
        case SDL_JOYBUTTONDOWN:
            printf("Pressed button %d \n", event.jbutton.button);
            break;

        case SDL_JOYBUTTONUP:
            printf("Released button %d \n", event.jbutton.button);
            break;
    }
}
```

The value of `event.jbutton.button` is an integer value and does not directly indicate the name of the face button. The chart below can help you interpret the code to correctly handle the buttons in your program.

|Button|Code|
|--- |--- |
|A|1|
|B|2|
|X|0|
|Y|3|
|L|4|
|R|5|
|Select|8|
|Start|9|

Note that it may be worth ignoring the labels of the buttons and instead aligning the controller with the feel of the buttons to hook into player’s experience and nostalgia. This can be especially important if the system’s original controller is labelled different from the gamepad.

### Directional Pad

The expected event for a digital direction pads is the `SDL_JOYHATMOTION` event type. However, the gamepads shipped with RetroFW systems treat the dpad as a joystick. Which means that the pad must be read as a joystick axis using the `SDL_JOYAXISMOTION` event type.

The following code demonstrates how to add this type to your code to determine the direction being pressed.

```cpp
case SDL_JOYAXISMOTION:
    if(event.jaxis.axis == 0)
    {
        printf("X axis: %d \n", event.jaxis.value);
    }
    else if(event.jaxis.axis == 1)
    {
        printf("Y axis: %d \n", event.jaxis.value);
    }
    break;
```

The following table shows how to interpret the `event.jaxis.axis` and `event.jaxis.value` values to determine the dpad position. It’s important to note that each axis has a separate centering event. Be careful not to zero out the handling of both axes in your code when interpreting the center value.

|Direction|Axis|Value|
|--- |--- |--- |
|Left|0|-32.767|
|Right|0|32.767|
|Up|1|-32,767|
|Down|1|32,767|
|Center (X)|0|0|
|Center (Y)|1|0|

### 2 Players

If your game needs to support multiple players, you’ll need to separate which controller you’re receiving an event from. Without separation, your code will treat both controllers as if they are the same device. The way to do this is to use the `event.jaxis.which` and `event.jbutton.which` attributes. These will count up from 0 for each gamepad plugged into the system. Currently, only 2 gamepads are supported meaning that you will receive gamepads 0 and 1.

The following code demonstrates how to identify each controller:

```cpp
case SDL_JOYBUTTONDOWN:
    printf("Controller %d pressed \n", event.jbutton.which);
    break;

case SDL_JOYBUTTONUP:
    printf("Controller %d releases \n", event.jbutton.which);
    break;

case SDL_JOYAXISMOTION:
    printf("Controller %d dpad \n", event.jaxis.which);
    break;
```

##

## GitHub Development Flow

When developing software it’s strongly recommended that you have version control. Version control helps by providing a history of your changes as well as providing a way for programmers to work together.

**Tip:** If you find yourself commenting out large portions of code “just in case you need it later” consider checking in more frequently. Not only will this will keep your code neat and tidy, but you have the code in a safe location you can retrieve it from at a later date.

While there are numerous options available for source control systems, Open Source developers typically prefer GitHub. This is due to Git being designed for OSS purposes and GitHub building smoothly on top with excellent services and interfaces.

### GPL Considerations

It’s absolutely amazing how much free software we have access to today. Nearly any system you can think of has at least one emulator available (often many!) and open source applications and games are plentiful. All the source code being available makes it possible to achieve ports to systems like the RS-97.

As with all things, there is a catch. If you make a fork of GPLed software and begin releasing versions of that software, the users have every right to ask for the source code. Answering every request for code can get rather annoying. The best way to get around this is to check into GitHub regularly. Keeping the code in GitHub up to date ensures that users can self-serve your latest code changes. And if they do ask, you can simply point them to your repository!

The key to being effective at this is really checking in often. Every small feature or breakpoint you add, take a quick moment to check in. Not only will this form a good habit, but it will also keep your workspace clean and make it easy to trace through previous changes.

### Collaboration

Once your code is available, others are going to want to help. You may be focused on a performance improvement but others want the menu system improved. Thankfully GitHub makes it easy to collaborate on changes in parallel.

![alt_text](https://lh5.googleusercontent.com/_cjwWrTrMm6haI_bC8NnGOE6_F_npym0hFEhU9Tc9hyzeofKWOcC8-99xNWABARwCF2DXGTR9libyTOsA1X-W4rAii-x0W1ekfHSxgozmr4bkXwp9maX8giGvyOl7SxjsFXNHqg-=s640 "image_tooltip")

In this scenario, others can click the **Fork** button on GitHub to start working on their own branch. They know have their own place to work that won’t affect you in the slightest. They can make changes, check in, etc.

Tip: Make sure your GitHub repository stays up to date! Contributors can end up wasting a lot of time trying to upgrade significantly out of date code and may not want to start over when you finally publish the latest.

When they’re done, they can issue a **Pull Request** to you. A **Pull Request** is a small change bundle that you can review and decide to accept or reject. You can leave comments on what you’d like to see changed before you accept it (e.g. replace hardcoded values) or you can accept simply accept the change and have it automatically integrated into your code!

![alt_text](https://lh6.googleusercontent.com/hgra28cKF_p6zfefFAYFeC3z-cR1-7KnFrcwOk-sjMLiRBbYWYIbSfdohCQpFWISPB0xAiGG6HIXre15rsA5D-OQwmiRWrY21jA2Jj6DWITYr7N72cJQSkiHJ6EKYJkPMjY95Ki3=s640 "image_tooltip")

Tip: Try not to submit large Pull Requests. The maintainer you’re submitting to needs to review your code. The larger it is, the more time this process will take. Smaller, focused changes are more likely to get accepted. Those smaller changes also help you build a relationship with the other developer and gives you a chance to learn what their preferences are and what pitfalls you might run into.

### Use a .gitignore file

Ever try to trace through changes in a GitHub repository but just get overwhelmed by all the `.o` binaries that were checked in? These files really dirty up our repositories without adding value to anyone. Worse yet, they change a lot and can really start to slow down your source control over time.

The best solution is not to check them in. That way they stay in your build environment where they belong and don’t need to darken your GitHub repository.

But how to prevent the files from getting checked in? Hand selecting files sounds like a lot of work!

Thankfully there’s a very easy solution. The `.gitignore` file placed at the root of your project can contains patterns of files you don’t want stored in your GitHub repository. Anything that matches these patterns will be automatically ignored when you check in.

Here’s an example file you can use as a starting point for your project.

```
*.o
*.a
.DS_Store
nbproject/**
**/*.ipk
```
