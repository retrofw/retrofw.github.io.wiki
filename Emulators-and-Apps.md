<h2> Retrofw v2.3 is out </h2>

### [2022-08-18: RetroFW v2.3][(https://github.com/retrofw/retrofw.github.io/releases/tag/v2.3](https://github.com/retrofw/retrofw.github.io/releases/tag/v2.3))

[Buildroot 2.3] [(https://github.com/retrofw/buildroot-retrofw-2.3/tree/2021.11.x](https://github.com/retrofw/buildroot-retrofw-2.3/tree/2021.11.x))

### Join our <a href="https://discord.gg/CX67MCH" rel="nofollow"><strong>Discord</strong> chat server</a> for more support

_RetroFW_ supports both **.OPK** and **.IPK** package formats. To install them follow the next instructions:

## Install OPK:

1. Download and save the desired **.opk** to your device. You have to save it into a top-level directory on your SD Card (e.g. "H:\data" or "H:\opk").
1. Put the SD Card in your RetroFW 2.0 and boot the device.
1. When GMenuNX is ready, press Select and choose "Update OPK links".
1. Wait for the scan to finish, go back to main screen and try your just installed application.

### Notes:

* OPK packages aren't installed the same way as IPK. They are just linked into GMenuNX app list with proper metadata. That's why the installation process is faster.
* The OPK file you download must be compatible with RetroFW v2.0. If it's not compatible, the OPK scanner will show a message saying in can't be installed.
* Some OPK packages supports multiple devices and platforms. In this case the OPK scanner will show a message saying that specific platform is unsupported and can't be installed. But if a supported platform is found, it will be linked by GMenuNX.
* You can manually install a single OPK file by using the GMenuNX's file Explorer.


## Install IPK

1. Download and save the desired **.ipk** to your device. You can save in any folder, even in the external SD card.
1. Using the the GMenuNX's Explorer, browse to the **.ipk** you want to install.
1. Select the **.ipk** and wait for the installation to finish. A message will be displayed on screen when it's done.
1. When the installation is done, go back to main screen and try your just installed application.

### Notes:

* It's common to see some warnings like **pkg_get_installed_files: failed** when installing, don't worry, just check if worked.
* Most emulators requires to find the roms, if you are using an external SD card you can access it in to the root of the system (previous of **retrofw** folder). Inside the **/media** folder, usually the directory named **mmcblk1p1** is your external SD card.
## Package list

The following list is a curated catalog of **OPK** and **IPK** _(Install Packages)_ available for the _RetroFW_.

### Apps

Download | Description | Dev / Port by
:------:|:------|:------:
[SimpleMenu](https://github.com/fgl82/simplemenu/releases/) | SDL frontend and launcher | [@fgl82](https://github.com/fgl82/simplemenu)
[PyMenu](https://github.com/JackD83/PyMenu/releases/latest) | Python frontend and launcher | [@JackD83](https://github.com/JackD83/PyMenu)
[Commander](https://github.com/od-contrib/commander/releases/latest/download/commander-retrofw.opk) | File manager | [@glebm](https://github.com/od-contrib/commander) 
[Glutexto](https://github.com/retrofw/glutexto/releases/download/latest/glutexto.ipk) | Text editor | [@jbanes](https://github.com/jbanes) 
[gnash](https://github.com/retrofw/gnash/releases/download/latest/gnash.ipk) | Gnash | [@gameblabla](https://github.com/gameblabla) 
[lgpt](https://github.com/retrofw/lgpt/releases/download/latest/lgpt.ipk) | LittleGPTracker | [@gameblabla](https://github.com/gameblabla) 
[o2xiv](https://github.com/scooterpsu/o2xiv/releases) | o2xiv -  Image Viewer | [@scooterpsu](https://github.com/scooterpsu) 
[BittCalc](https://github.com/szymor/bittboy-calc/releases/download/v0.1-retrofw/calc.opk) | BittCalc -  Calculator | [@szymor](https://github.com/szymor) 
[GMU](https://github.com/JORGETECH/gmu/releases/download/v0.10.1-retrofw-opk/gmu-retrofw.opk) | <details><summary>GMU Music Player</summary>![GMU](https://user-images.githubusercontent.com/14333377/108400442-7b1b4400-721b-11eb-8d7a-f5b6510f775f.png)</details> | [@JORGETECH](https://github.com/JORGETECH/gmu)

### Tools

Download | Description | Dev / Port by
:------:|:------|:------:
[BattLog](https://github.com/retrofw/battlog/releases/latest/download/battlog.opk) | <details><summary>Log battery discharge profile</summary>![battlog](https://user-images.githubusercontent.com/348516/54378382-f3f3e780-4665-11e9-91d4-45d640d18893.png)</details> | [@pingflood](https://github.com/retrofw/battlog)
[ComicTheme](https://github.com/Poligraf/retrofw-comictheme/releases/download/2/NewComicBook.tar.gz) | <details><summary>Comic book Gmenunx Theme</summary>![ComicTheme](https://static.wixstatic.com/media/a27d24_929dea658480426293ee05b47598305a~mv2.gif)</details> | [@Poligraf](https://github.com/Poligraf/retrofw-comictheme/)
[IO Tester](https://github.com/retrofw/iotester/releases/download/initial/iotester.ipk) | Input/output tester for the RetroGame | [@pingflood](https://github.com/retrofw/iotester)
[PixMassage](https://github.com/retrofw/pixmassage/releases/latest/download/pixmassage.opk) | <details><summary>Try to fix LCD stuck pixel</summary>![pixmassage](https://user-images.githubusercontent.com/348516/54378131-631d0c00-4665-11e9-86c2-ddc3880de5d2.png)</details> | [@pingflood](https://github.com/retrofw/pixmassage)
[GPmark](https://github.com/retrofw/gpmark/releases/download/latest/gpmark.ipk) | Graphics benchmark | [@pingflood](https://github.com/retrofw/gpmark)
~~[Midi Enabler](https://github.com/scooterpsu/midi-enabler/releases/download/latest/midi-enabler.ipk)~~ | ~~Midi Enabler for RetroFW v1.2~~ | [@scooterpsu](https://github.com/scooterpsu/midi-enabler)
[Terminal](https://github.com/retrofw/rs97_st-sdl/releases/download/2019-02-23/st-sdl-terminal.ipk) | Command-line terminal application | [@benob](https://github.com/benob/rs97_st-sdl) |

### Emulators

Download | System | Dev / Port by
:------:|:------|:------:
[beebm](https://github.com/Poligraf/beebem-rg350/releases/tag/2) | BBC Micro `updated 13/02/2021`| [@jeremyrayner ](https://github.com/jeremyrayner/beebem-rg350)
[colem](https://github.com/retrofw/colem/releases/latest/download/colem.opk) | ColecoVision | [@pingflood](https://github.com/retrofw/colem)
[DCaSTaway](https://github.com/Poligraf/atarist-retrofw/releases/tag/1) | Atari ST `updated 22/02/2021` | [@Poligraf](https://github.com/Poligraf/atarist-retrofw) 
[daphne](https://github.com/Poligraf/daphneretrofw/releases/download/1/Daphne.opk) | Daphne (beta version) | [@Poligraf](https://github.com/Poligraf/daphneretrofw) 
[dingux-2600](https://github.com/retrofw/dingux-2600/releases/latest/download/dingux-2600.opk) | Atari 2600 | [@pingflood](https://github.com/retrofw/dingux-2600) 
[dingux-atari](https://github.com/retrofw/dingux-atari/releases/latest/download/dingux-atari.opk) | Atari 800 | [@pingflood](https://github.com/retrofw/dingux-atari) 
[dingux-cap32](https://github.com/retrofw/dingux-cap32/releases/latest/download/dingux-cap32.opk) | Amstrad CPC | [@pingflood](https://github.com/retrofw/dingux-cap32) 
[dingux-msx](https://github.com/retrofw/dingux-msx/releases/latest/download/dingux-msx.opk) | MSX | [@pingflood](https://github.com/retrofw/dingux-msx) 
[dingux-vectrex](https://github.com/retrofw/dingux-vectrex/releases/latest/download/dingux-vectrex.opk) | Dingux-Vectrex | [@pingflood](https://github.com/retrofw/dingux-vectrex)
[dosbox](https://github.com/jbanes/rs97-dosbox/releases/latest) | DOSBox - MS-DOS Emulator | [@jbanes](https://github.com/jbanes) 
[fba-a320](https://github.com/retrofw/fba-a320/releases/latest/download/fba-a320.opk) | FB Alpha - Arcade and Console - A320 version | [@pingflood](https://github.com/retrofw/fba-a320) 
[fbasdl](https://github.com/retrofw/fba-sdl/releases/download/latest/fbasdl.ipk) | FB Alpha - Arcade and Console - GCW0 version | [@pingflood](https://github.com/retrofw/fba-sdl)
[fceux](https://github.com/plrguez/fceux-for-retrogame/releases) | NES `preferred` (Active development)| [@prlguez](https://github.com/plrguez/fceux-for-retrogame) 
[fceux_old](https://github.com/retrofw/fceux/releases/latest/download/fceux.opk) | NES | [@pingflood](https://github.com/retrofw/fceux) 
[gngeo](https://github.com/jbanes/gngeo/releases/latest) | NeoGeo ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true)| [@jbanes](https://github.com/jbanes/gngeo) 
~~[gpsp](https://github.com/retrofw/gpsp/releases/download/latest/gpsp.ipk)~~ | ~~Game Boy Advance~~ (deprecated in favor of regba) | [@pingflood](https://github.com/retrofw/gpsp) 
[gambatte](https://github.com/bardeci/dot-matrix-simulator/releases/latest) | Game Boy / Game Boy Color | [@hi-ban](https://github.com/bardeci/dot-matrix-simulator) 
[gme](https://github.com/Poligraf/retrofw_junk/releases/tag/music) | Game Music Emulator (plays  .ay,.gbs,.gym,.hes,.kss,.nsf,.nsfe,.sap,.spc,.vgm,.vgz formats) | [@Poligraf](https://bitbucket.org/mpyne/game-music-emu/wiki/Home)
[handy](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/retrofw/handy_retrofw.opk) | Atari Lynx | [@gameblabla](https://github.com/gameblabla) 
[jzintv](https://github.com/retrofw/jzintv/releases/download/latest/jzintv.ipk) | Intellivision | [@pingflood](https://github.com/retrofw/jzintv) 
[mame4all](https://gitlab.com/bopbopbopbop/mame4all-rs97/-/releases) | MAME / Arcade | [@bopbopbopbop](https://gitlab.com/bopbopbopbop/mame4all-rs97) 
[midpath](https://github.com/jbanes/midpath/releases/latest/download/midpath.opk) | MIDPath - Java J2ME | [@jbanes](https://github.com/jbanes/midpath)
[neo4all](https://github.com/retrofw/neo4all/releases/latest/download/neo4all.opk) | NeoGeo CD | [@pingflood](https://github.com/retrofw/neo4all) 
[openbor](https://github.com/Poligraf/openbor_retrofw_6391/releases/download/3/openbor.opk) | Open BOR `updated 27/2/2021` | [@Poligraf](https://github.com/Poligraf/openbor_retrofw_6391) 
[oswan](https://github.com/retrofw/oswan/releases/download/latest/oswan.ipk) | WonderSwan | [@gameblabla](https://github.com/gameblabla) 
[pcsx4all](https://github.com/retrofw/pcsx4all/releases/latest/download/pcsx4all.opk) | Playstation (PSOne) | [@pingflood](https://github.com/retrofw/pcsx4all)
[fake08](https://github.com/Poligraf/fake-08/releases/download/1/fake08.opk) | Pico8.  `Preferred added 29/11/2021` Almost 100% game compatibility. Plays p8 and png and has sound. Minor save problems | [@Poligraf](https://github.com/Poligraf/fake-08)  
[tac08](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/retrofw/tac08_retrofw.opk) | Pico8. Plays p8 only. Sound issues `not fixable for now`. Almost 100% game compatibility | [@gameblabla](https://github.com/gameblabla) 
[retro8](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/retrofw/retro8_retrofw.opk) | Pico8. Plays p8 and png. Not all games run | [@gameblabla](https://github.com/gameblabla) 
[picodrive](https://github.com/irixxxx/picodrive/releases/download/v2.00-alpha1/PicoDrive-retrofw_2.00-alpha1.opk) <a href="https://github.com/retrofw/retrofw.github.io/wiki/RetroArcade-Mini#picodrive">![Partial RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad-half24px.png?raw=true)</a>| Mega Drive / Sega CD / Sega 32X | [@irixxxx](https://github.com/irixxxx/picodrive) 
[pocketsnes](https://github.com/retrofw/pocketsnes/releases/latest/download/pocketsnes.opk) | Super NES ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true) | [@pingflood](https://github.com/retrofw/pocketsnes) 
[pokemini](https://github.com/retrofw/pokemini/releases/download/latest/pokemini.ipk) | PokéMini | [@pingflood](https://github.com/retrofw/pokemini) 
[prosystem-od](https://github.com/retrofw/prosystem-od/releases/latest/download/prosystem-od.opk) | Atari 7800 | [@pingflood](https://github.com/retrofw/prosystem-od) 
[race-od](https://github.com/retrofw/race-od/releases/latest/download/race-od.opk) | Neo Geo Pocket | [@pingflood](https://github.com/retrofw/race-od) 
[regba](https://github.com/retrofw/regba/releases/latest/download/regba.opk) | Game Boy Advance ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true) | [@pingflood](https://github.com/retrofw/regba)
[rpgmaker](https://gitlab.com/gameblabla/gameblabla-releases/-/raw/master/opk/retrofw/EasyRPG_retrofw.opk?inline=false) | Easyrpg (RPG Maker 2000) | [@gameblabla](https://github.com/gameblabla/Player)  
[scummvm](https://github.com/jbanes/scummvm/releases/tag/2.1.0-RetroFW-RC5) | ScummVM | [@jbanes](https://github.com/jbanes/scummvm) 
[sms_sdl](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/retrofw/smsplus_retrofw.opk) | Master System / Game Gear | [@gameblabla](https://github.com/gameblabla) 
[fuse](https://github.com/plrguez/fuse-od/releases) | ZX Spectrum `(preferred)` | [@plrguez](https://github.com/plrguez/fuse-od)
[sid](https://github.com/Poligraf/retrofw_junk/releases/download/sid/sid.opk) | SID Music Player | [@Poligraf](https://github.com/Poligraf/retrofw_junk/releases/tag/sid) 
[speccy](https://github.com/retrofw/speccy/releases/download/latest/speccy.ipk) | ZX Spectrum | [@pingflood](https://github.com/retrofw/speccy) 
[temper](https://github.com/jbanes/temper/releases/latest/) | PC-Engine ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true) | [@jbanes](https://github.com/jbanes/temper) 
[ti92](https://github.com/Poligraf/dingux-tis/releases/download/1/ti92.opk) | Texas Instruments 92 | [@Poligraf](https://github.com/Poligraf/dingux-tis)
[ti99](https://github.com/Poligraf/dingux-tis/releases/download/1/ti99.opk) | Texas Instruments 99 | [@Poligraf](https://github.com/Poligraf/dingux-tis)
[uae4all](https://github.com/retrofw/uae4all/releases/download/latest/uae4all.ipk) | Amiga | [@pingflood](https://github.com/retrofw/uae4all) 
[vice](https://github.com/Poligraf/vice-retrofw/releases/tag/2) | Commodore 64 `updated 15/02/2021` | [@gameblabla](https://github.com/gameblabla) 
[potator](https://github.com/turtleletortue/potator/releases/latest/download/potator.opk) | Watara Supervision | [@turtleletortue](https://github.com/turtleletortue/potator)
[Retro Arch Official Always Up to date](https://buildbot.libretro.com/nightly/dingux/retrofw-mips32/RetroArch.7z) | Retroarch Official <br> </br> Install instructions <br> </br> 1) Grab zip, add install opk to your retrofw system. <br> </br> 2) Add the `.retroarch` folder from zip to `/home/retrofw/.retroarch` or equivalent <br> </br> 3) Enable `Hotkey Enable` in `Settings -> Input -> Hotkeys` to any button (example select). Now hotkey in addition to other button will allow you to save,load and do everything else that you can do with a controller with more buttons.  <br> </br>   4) (Optional) Add cheats from [https://github.com/libretro/libretro-database/tree/master/cht](https://github.com/libretro/libretro-database/tree/master/cht) to the cheats folder in `.retroarch`   | [@Retroarch](https://buildbot.libretro.com/nightly/dingux/retrofw-mips32/)
[Snes Retroarch core](https://github.com/Poligraf/retroarch_cores_retrofw/releases/download/snes1/snes9x2005_libretro.so) | Retroarch snes core <br> </br> Add .so core to `/home/retrofw/.retroarch/cores` or equivalent. <br> </br>  See help for other cores for retrofw in the following link [https://github.com/Poligraf/retroarch_cores_retrofw/tree/main/retrofw](https://github.com/Poligraf/retroarch_cores_retrofw/tree/main/retrofw) for retroarch help | [@Poligraf](https://github.com/Poligraf/retroarch_cores_retrofw/blob/main/retrofw/)
[xmame 2.0 (alpha)](https://www.dropbox.com/s/ohbvfkp31s8rm4w/xmame_2.0_alpha.opk?dl=0) | Arcade | [@slaanesh](https://github.com/slaanesh-dev)

### Ports

Download | Title | Dev / Port by
:------:|:------|:------:
[2048](https://codeberg.org/attachments/792fec25-62da-4410-b1cb-0d14ef670fc0) | <details><summary>2048</summary>![apricots](https://telegra.ph/file/1552f2722123d084e61eb.jpg)</details> | [@massivebox](https://codeberg.org/massivebox/retrofw-2048) 
[abbaye](https://github.com/retrofw/abbaye/releases/download/latest/abbaye.ipk) | l'Abbaye des Morts | [@gameblabla](https://github.com/gameblabla) 
[anarch](https://github.com/szymor/anarch/releases/download/r1/anarch.opk) | <details><summary>Anarch</summary>![anarch](https://raw.githubusercontent.com/szymor/anarch/master/media/3screens.png)</details> | [@szymor](https://github.com/szymor) 
[apricots](https://github.com/retrofw/apricots/releases/latest/download/apricots.opk) | <details><summary>Apricots</summary>![apricots](https://user-images.githubusercontent.com/348516/58485561-ace0a300-813a-11e9-97f5-3e6b3a2b86a8.png)</details> | [@pingflood](https://github.com/retrofw/apricots) 
[arkanoid](https://github.com/retrofw/arkanoid/releases/latest/download/arkanoid.opk) | <details><summary>Arkanoid</summary>![arkanoid](https://user-images.githubusercontent.com/348516/72462603-2c95ad80-37b0-11ea-9d82-276c079b1a25.png)</details> | [@pingflood](https://github.com/retrofw/arkanoid) 
[ascii](https://github.com/Poligraf/asciiportal-retrofw/releases/download/1/ascii.opk) | <details><summary>Ascii portal (Portal demake)</summary>![ascii](https://i2.wp.com/www.linuxlinks.com/wp-content/uploads/2017/12/Screenshot-ASCIIPortal.jpg?w=642&ssl=1)</details> | [@Poligraf](https://github.com/Poligraf/asciiportal-retrofw)
[barbiesa](https://github.com/retrofw/retrofw.github.io/releases/download/repack/barbiesa.opk) | <details><summary>Barbie Seahorse Adventure</summary>![barbiesa](https://cdn.discordapp.com/attachments/498186370821521408/753102985701097542/unknown.png)</details> | [Phil Hassey](http://www.imitationpickles.org/barbie/)
[bermuda](https://github.com/Poligraf/bermuda-retrofw/releases/download/1/bermuda.opk) | <details><summary>Bermuda Syndrome</summary>![bermuda](https://upload.wikimedia.org/wikipedia/en/2/2e/Bermudascreen.jpeg)</details> | [@Poligraf](https://github.com/Poligraf/bermuda-retrofw)
[biniax2](https://github.com/retrofw/retrofw.github.io/releases/download/repack/biniax2.opk) | <details><summary>Biniax2</summary>![biniax2](https://cdn.discordapp.com/attachments/498186370821521408/753103765040791642/unknown.png)</details> | [Jordan Tuzsuzov](http://biniax.com)
[blockout2](https://github.com/retrofw/blockout2/releases/latest/download/blockout2.opk) | <details><summary>BlockOut 2</summary>![blockout2](https://user-images.githubusercontent.com/348516/58579992-885ff600-8222-11e9-9f45-3d75f29039fd.png)</details> | [@pingflood](https://github.com/retrofw/blockout2)
[blockrage](https://github.com/retrofw/retrofw.github.io/releases/download/repack/blockrage.opk) | <details><summary>Blockrage</summary>![blockrage](https://cdn.discordapp.com/attachments/498186370821521408/753104174022918194/unknown.png)</details> | [Jiri Svoboda](http://blockrage.sourceforge.net)
[cannonball](https://github.com/retrofw/cannonball/releases/download/latest/cannonball.ipk) | The Enhanced OutRun Engine | [@gameblabla](https://github.com/gameblabla) 
[cannonfodder](https://github.com/retrofw/retrofw.github.io/releases/download/repack/cannonfodder.opk) | <details><summary>Cannon Fodder</summary>![cannonfodder](https://cdn.discordapp.com/attachments/498186370821521408/753104782880931920/unknown.png)</details> | [@OpenFodder](https://github.com/OpenFodder/openfodder)
[cavestory](https://github.com/koszanski/cavestory/releases/latest/download/cavestory.opk) | <details><summary>Cave Story</summary>![cavestory](https://user-images.githubusercontent.com/348516/58577433-d4a83780-821c-11e9-820f-270ea35d72de.png)</details> | [@koszanski](https://github.com/koszanski/cavestory)
[chess](https://github.com/Poligraf/spartak-chess-retrofw/releases/download/1/spartak.opk) | Chess (Stockfish) | [@Poligraf](https://github.com/Poligraf/spartak-chess-retrofw) 
[chocolate-doom](https://github.com/retrofw/chocolate-doom/releases/download/latest/chocolate-doom.ipk) | Chocolate Doom | [@gameblabla](https://github.com/gameblabla) 
[Circuit Dude](http://www.crait.net/download.php?file=CircuitDudeOPK.zip) | <details><summary>Circuit Dude</summary>![Circuit Dude](http://crait.net/i/CircuitDudeBB2.png)</details> | [@crait](http://crait.net/)
[clue-1994](https://github.com/Poligraf/the-clue_retrofw/releases/download/1/clue.opk) | <details><summary>The Clue!</summary>![clue-1994](https://upload.wikimedia.org/wikipedia/en/7/7b/TheClue-HollandStreet.PNG)</details> | [@Poligraf](https://github.com/Poligraf/the-clue_retrofw)
[omnispeak](https://github.com/Poligraf/omnispeak_retrofw/releases/tag/1) | <details><summary>Commander Keen 4-6 (Faithful to original games) `(preferred)`</summary>![omnispeak](https://davidgow.net/images/omnispeak-4.png)</details> | [@Poligraf](https://github.com/Poligraf/omnispeak_retrofw)
[commander-genius](https://github.com/Poligraf/Commander-Genius_retrofw/releases/download/1.8.3/cg.opk) | <details><summary>Commander Keen 1-6 (Enhanced version with modern tweaks)</summary>![commander-genius](http://clonekeenplus.sourceforge.net/img/keendark.jpg)</details> | [@Poligraf](https://github.com/Poligraf/Commander-Genius_retrofw)
[coppergreen](https://github.com/retrofw/retrofw.github.io/releases/download/repack/coppergreen.opk) | <details><summary>Coppergreen</summary>![coppergreen](https://cdn.discordapp.com/attachments/498186370821521408/753105196980109432/unknown.png)</details> | xturrican
[czdoom](https://github.com/scooterpsu/czdoom/releases/download/latest/czdoom.opk) | CZDoom | [@scooterpsu](https://github.com/scooterpsu/czdoom) 
[DevilutionX](https://github.com/diasurgical/devilutionX/releases/latest/download/devilutionx-retrofw.opk) | DevilutionX (Diablo 1) | [@glebm](https://github.com/diasurgical/devilutionX/) 
[digger](https://github.com/jbanes/dingoo-digger/releases/latest/download/digger.opk) | <details><summary>Digger</summary>![digger](https://media.discordapp.net/attachments/498186370821521408/768288501183152188/digger1.png)</details> | [@jbanes](https://github.com/jbanes/dingoo-digger/) 
[eduke32](https://github.com/retrofw/eduke32/releases/latest/download/eduke32.opk) <a href="https://github.com/retrofw/retrofw.github.io/wiki/RetroArcade-Mini#eduke">![Partial RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad-half24px.png?raw=true)</a> | <details><summary>Eduke32 (Duke Nukem 3D)</summary>![eduke32](https://user-images.githubusercontent.com/348516/72466702-286d8e00-37b8-11ea-89be-a8ef5996eb37.png)</details> | [@pingflood](https://github.com/retrofw/eduke32) 
[fheroes2](https://github.com/Poligraf/homm2_retrofw/releases/tag/1) | <details><summary>FHeroes2 (Heroes of Might and Magic 2 Engine)</summary>![fheroes2](https://user-images.githubusercontent.com/348516/58577393-ba6e5980-821c-11e9-817b-5e70a45140d9.png)</details> | [@Poligraf](https://github.com/Poligraf/homm2_retrofw)
[fruity](https://github.com/retrofw/retrofw.github.io/releases/download/repack/fruity.opk) | <details><summary>Fruit'Y</summary>![fruity](https://cdn.discordapp.com/attachments/498186370821521408/757299132133146714/fruity_screenshot2.jpg)</details> | [Retro Guru](http://www.retroguru.com/fruity/) 
[fleshchasmer](https://github.com/szymor/FleshChasmer/releases) | FleshChasmer | [@szymor](https://github.com/szymor/FleshChasmer)
[ganbare](https://github.com/retrofw/Ganbare-Natsuki-San/releases/download/latest/ganbare.ipk) | Ganbare-Natsukisan | [@gameblabla](https://github.com/gameblabla) 
[gemrb](https://github.com/Poligraf/germrb_retrofw/releases/tag/3) | <details><summary>Baldur's Gate,IceWind Dale and Planescape Torment Engine </summary>![gemrb](https://upload.wikimedia.org/wikipedia/en/9/94/BG2DlgImoen.png) </details> | [@Poligraf](https://github.com/Poligraf/germrb_retrofw) 
[gianasreturn](https://github.com/retrofw/retrofw.github.io/releases/download/repack/gianasreturn.opk) | <details><summary>Giana's Return</summary>![gianasreturn](https://cdn.discordapp.com/attachments/498186370821521408/753105627940651088/unknown.png)</details> | [Giana's Return Devs](https://www.gianas-return.de)
[griffon](https://github.com/retrofw/retrofw.github.io/releases/download/repack/griffon.opk) | <details><summary>The Griffon Legend</summary>![griffon](https://cdn.discordapp.com/attachments/498186370821521408/753468357453283418/unknown.png)</details> | [Syn9](https://web.archive.org/web/20080418232806/http://syn9.thingie.net/?table=griffonlegend)
[hcl](https://github.com/retrofw/hydracastlelabyrinth/releases/latest/download/hcl.opk) | <details><summary>Hydra Castle Labyrinth ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true)</summary>![hcl](https://user-images.githubusercontent.com/348516/72468896-f3b00580-37bc-11ea-9a2b-524a6e1e4fa9.png) </details> | [@pingflood](https://github.com/retrofw/hydracastlelabyrinth) 
[hocoslamfy](https://github.com/scooterpsu/hocoslamfy/releases/download/latest/hocoslamfy.opk) | <details><summary>Hocoslamfy ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true)</summary>![hocoslamfy](https://user-images.githubusercontent.com/3433982/71531969-30c06080-28bf-11ea-811c-2c247bd486f3.png)</details> | [@scooterpsu](https://github.com/scooterpsu/hocoslamfy) 
[homingfever](https://github.com/retrofw/homingfever/releases/latest/download/homingfever.opk) | <details><summary>Homing Fever</summary>![homingfever](https://user-images.githubusercontent.com/348516/58564935-43c56200-8204-11e9-8a1e-ed0663faa563.png)</details> | [@pingflood](https://github.com/retrofw/homingfever) 
[jiljil](https://gitea.massivebox.net/attachments/5f64b495-0cb0-49ae-8434-21e43293e1c2) | <details><summary>JilJil</summary>![jiljil](https://telegra.ph/file/5003fb643c6dbb9e5b72a.jpg)</details> | [@massivebox](https://gitea.massivebox.net/massivebox/retrofw-jiljil)
[johnny](https://github.com/huntergdavis/jc_reborn/blob/sdl_12_retrofw/bin/johnny.ipk) | <details><summary>Johnny Castaway</summary>![jiljil](https://miro.medium.com/max/1062/1*m2WvoIyEIDv1lqYDG6YMIA.png)</details> | [@Hunter Davis](https://github.com/huntergdavis/jc_reborn)
[jinyoung](https://github.com/guangmingwan/rs97-jy/releases) | Jin Yong Legend (Chinese game) | [@guangmingwan](https://github.com/guangmingwan/rs97-jy) 
[just4qix](https://github.com/retrofw/just4qix/releases/latest/download/just4qix.opk) | <details><summary>Just4Qix</summary>![just4qix](https://user-images.githubusercontent.com/348516/58564834-1082d300-8204-11e9-9ed5-dc080ab5aa4c.png)</details> | [@pingflood](https://github.com/retrofw/just4qix)
[kof](https://github.com/retrofw/bennugd/releases/download/2020-01-20/kof.opk) | <details><summary>KOF Flames Of Courage</summary>![kof](https://user-images.githubusercontent.com/348516/72752303-9e9b3780-3ba0-11ea-9d5c-a83946f90351.png)</details> | [@steward-fu](https://github.com/retrofw/bennugd) 
[lastmission](https://github.com/retrofw/retrofw.github.io/releases/download/repack/lastmission.opk) | <details><summary>The Last Mission</summary>![lastmission](https://cdn.discordapp.com/attachments/498186370821521408/753106358622093332/unknown.png)</details> | [@dmitrysmagin](https://github.com/dmitrysmagin/last-mission)
[liero](https://github.com/retrofw/liero/releases/latest/download/liero.opk) | <details><summary>Liero</summary>![liero](https://user-images.githubusercontent.com/348516/58580864-7a12d980-8224-11e9-8f93-a65db101424f.png)</details> | [@pingflood](https://github.com/retrofw/liero)
[mahjong](https://github.com/szymor/shisen-seki/releases/download/v0.2.2/Shisen-Seki.opk) | <details><summary>Mahjong (Shisen-Seki)</summary>![mahjong](http://artur-rojek.eu/img/shisen.png)</details> | [@szymor](https://github.com/szymor/shisen-seki) 
[meritous](https://github.com/retrofw/meritous/releases/latest/download/meritous.opk) | <details><summary>Meritous</summary>![meritous](https://user-images.githubusercontent.com/348516/72530869-112daf80-384f-11ea-81bc-f27f4642eab7.png)</details> | [@pingflood](https://github.com/retrofw/meritous) 
[Midnight Wild](http://www.crait.net/download.php?file=MidnightWildOPK.zip) | <details><summary>Midnight Wild</summary>![Midnight Wild](http://crait.net/i/MidnightWildBittBoy1.png)</details> | [@crait](http://crait.net/) 
[MineSweeper](https://github.com/jbanes/MineSweeper/releases/latest/download/MineSweeper.opk) | <details><summary>MineSweeper</summary>![MineSweeper](https://user-images.githubusercontent.com/381314/91664911-d3b52400-eab7-11ea-8f40-dcba1a1524fb.png)</details> | [@jbanes](https://github.com/jbanes/MineSweeper) 
[Mini Metal Slug](https://github.com/szymor/minislug/releases/download/r2/minislug.opk) | Mini Metal Slug | [@szymor](https://github.com/szymor/minislug) 
[Modite Adventure](https://github.com/szymor/modite-adventure/releases/download/retrofw-r1/modite.opk) | Modite Adventure | [@szymor](https://github.com/szymor/modite-adventure)
[mrdrillux](https://github.com/jbanes/rs97-mrdrillux/releases/latest) | Mr Drillux ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true) | [@jbanes](https://github.com/jbanes) 
[noiz2sa](https://github.com/szymor/noiz2sa-linux/releases/download/r1/noiz2sa.opk) | noiz2sa | [@szymor](https://github.com/szymor/noiz2sa-linux)
[ns-shaft](https://github.com/retrofw/retrofw.github.io/releases/download/repack/ns-shaft.opk) | <details><summary>NS-Shaft</summary>![ns-shaft](https://cdn.discordapp.com/attachments/498186370821521408/754749467080523887/unknown.png)</details> | [@steward-fu](https://github.com/steward-fu)
[openjazz](https://github.com/scooterpsu/OpenJazz/releases/download/latest/openjazz.opk) | OpenJazz (Jazz Jackrabbit) ![RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad24px.png?raw=true) | [@scooterpsu](https://github.com/scooterpsu/OpenJazz) 
[opentyrian](https://github.com/retrofw/opentyrian/releases/latest/download/opentyrian.opk) <a href="https://github.com/retrofw/retrofw.github.io/wiki/RetroArcade-Mini#opentyrian">![Partial RetroArcade Gamepad Support](https://github.com/retrofw/retrofw.github.io/blob/master/icons/gamepad/gamepad-half24px.png?raw=true)</a> | <details><summary>Open Tyrian</summary>![opentyrian](https://user-images.githubusercontent.com/348516/58504960-32c41480-8162-11e9-983b-288c97f497a6.png)</details> | [@pingflood](https://github.com/retrofw/opentyrian) 
[pang](https://github.com/retrofw/pang/releases/latest/download/pang.opk) | <details><summary>Pang</summary>![pang](https://user-images.githubusercontent.com/348516/72532278-e09b4500-3851-11ea-91f2-aee0a8061d17.png)</details> | [@pingflood](https://github.com/retrofw/pang) 
[paranoia](https://github.com/jbanes/c-paranoia/releases/latest/download/Paranoia.opk) | <details><summary>Paranoia</summary>![paranoia](https://user-images.githubusercontent.com/381314/91680502-0e977600-eb11-11ea-8668-8adaddcfc9cc.png) ![paranoia](https://user-images.githubusercontent.com/381314/91680511-12c39380-eb11-11ea-8512-1b3a2f61dbc2.png)</details> | [@jbanes](https://github.com/jbanes/c-paranoia)
[pong](https://github.com/Poligraf/pong_retrofw/releases/download/1/pong.opk) | <details><summary>PONG</summary>![pong](https://www.funstockretro.co.uk/news/wp-content/uploads/2017/07/Pong-653x400.png)</details> | [@Poligraf](https://github.com/Poligraf/pong_retrofw)
[powder](https://github.com/retrofw/retrofw.github.io/releases/download/repack/powder.opk) | <details><summary>POWDER</summary>![powder](https://cdn.discordapp.com/attachments/498186370821521408/753470284811599942/unknown.png)</details> | [Jeff Lait](http://www.zincland.com/powder/index.php?pagename=about)
[prince](https://github.com/Poligraf/sdl-pop_retrofw/releases/download/1.1.4/prince.opk) | <details><summary>Prince of Persia 1</summary>![prince](https://upload.wikimedia.org/wikipedia/commons/9/94/Prince_of_Persia_1_-_MS-DOS_-_Level_12.png)</details> | [@Poligraf](https://github.com/Poligraf/sdl-pop_retrofw)
[profanation](https://github.com/retrofw/profanation/releases/latest/download/profanation.opk) | <details><summary>Profanation Deluxe</summary>![profanation](https://user-images.githubusercontent.com/348516/72532985-1856bc80-3853-11ea-8cca-f696dc7d871c.png)</details> | [@pingflood](https://github.com/retrofw/profanation)
[promesst](https://github.com/szymor/promesst/releases/download/r1-retrofw/promesst.opk) | Promesst | [@szymor](https://github.com/szymor/promesst)
[quake](https://github.com/retrofw/quake/releases/download/latest/quake.ipk) | Quake | [@gameblabla](https://github.com/gameblabla) 
[quake2](https://github.com/retrofw/quake2/releases/download/latest/quake2.ipk) | Quake 2 | [@gameblabla](https://github.com/gameblabla)
[rsp](https://github.com/Poligraf/race-into-space_retrofw/releases/download/1/rsp.opk) | <details><summary>Race into space</summary>![rsp](https://upload.wikimedia.org/wikipedia/commons/1/1f/BARIS_TheCape.jpg)</details> | [@Poligraf](https://github.com/Poligraf/race-into-space_retrofw) 
[REminiscence](https://github.com/scooterpsu/REminiscence/releases/download/latest/reminiscence.ipk) | <details><summary>REminiscence</summary>![REminiscence](https://user-images.githubusercontent.com/3433982/61757980-d57ac700-ad90-11e9-970b-674336adbd7e.png)</details> | [@scooterpsu](https://github.com/scooterpsu/REminiscence) 
[rockbot](https://github.com/retrofw/rockbot/releases/download/latest/rockbot.ipk) | Rockbot | [@pingflood](https://github.com/retrofw/rockbot) 
[rott](https://github.com/scooterpsu/rott-rs97/releases/) | <details><summary>Rise Of The Triad</summary>![rott](https://user-images.githubusercontent.com/3433982/60521264-f3cf3480-9cb4-11e9-878a-61d22820e9c4.png)</details> | [@scooterpsu](https://github.com/scooterpsu/rott-rs97/)
[sorr](https://github.com/retrofw/bennugd/releases/download/2020-01-20/sorr.opk) | <details><summary>Streets of Rage Remake</summary>![sorr](https://user-images.githubusercontent.com/348516/72756444-0014d380-3bac-11ea-8663-364118f2ec75.png)</details> | [@steward-fu](https://github.com/retrofw/bennugd) 
[strange](https://github.com/Poligraf/strange_adventures_infinite_space_retrofw/releases/download/1/strange.opk) | <details><summary>Strange Adventures in Infinite Space `updated 1/3/2021`</summary>![strange](http://www.infinitespacegames.com/wp-content/uploads/2012/11/sais11.jpg)</details> | [@Poligraf](https://github.com/Poligraf/strange_adventures_infinite_space_retrofw)
[shifty](https://github.com/retrofw/shifty/releases/latest/download/shifty.opk) | <details><summary>Shifty Pills</summary>![shifty](https://user-images.githubusercontent.com/348516/72733384-89111800-3b76-11ea-94b5-62aef82e59f0.png)</details> | [@pingflood](https://github.com/retrofw/shifty/releases) 
[skifree](https://github.com/retrofw/retrofw.github.io/releases/download/repack/skifree.opk) | <details><summary>SkiFree</summary>![skifree](https://cdn.discordapp.com/attachments/498186370821521408/753474452636827688/unknown.png)</details> | [The Cheese](https://ski.ihoc.net)
[Slitherlink](https://github.com/glebm/od-slitherlink/releases/latest/download/slitherlink-retrofw.opk) | <details><summary>Slitherlink</summary>![Slitherlink](https://user-images.githubusercontent.com/216339/78387246-e7c32b00-75d6-11ea-9e8e-196cddf4697d.png)</details> | [@glebm](https://github.com/glebm/od-slitherlink)
[sop](https://github.com/Poligraf/sopwidth_retrofw/releases/download/1/sopwith.opk) | <details><summary>Sopwith (1984)</summary>![sop](https://upload.wikimedia.org/wikipedia/commons/9/97/Sopwith-screenshot.png)</details> | [@Poligraf](https://github.com/Poligraf/sopwidth_retrofw)
[smw](https://github.com/retrofw/smw/releases/latest/download/smw.opk) | <details><summary>Super Mario War</summary>![smw](https://user-images.githubusercontent.com/348516/72736484-8fa28e00-3b7c-11ea-99a0-6ec407a44967.png)</details> | [@pingflood](https://github.com/retrofw/smw)
[snake](https://github.com/GrenderG/RSnake/releases/download/0.0.1/rsnake.opk) | Snake| [@Grender]( https://github.com/GrenderG/RSnake)
[Sokoban](https://github.com/szymor/sokoban/releases) | Sokoban| [@szymor]( https://github.com/szymor/sokoban)
[supertux](https://github.com/JORGETECH/supertux-retrofw/releases/download/v0.1.3-retrofw-opk/supertux-retrofw.opk) | <details><summary>Supertux (Mario-like platformer)</summary>![supertux](https://user-images.githubusercontent.com/14333377/108400377-6b9bfb00-721b-11eb-938c-c7d801b0a9e1.png)</details> | [@JORGETECH](https://github.com/JORGETECH/supertux-retrofw)
[syobon](https://github.com/retrofw/retrofw.github.io/releases/download/repack/syobon.opk) | <details><summary>Syobon Action (Cat Mario)</summary>![syobon](https://cdn.discordapp.com/attachments/498186370821521408/753475517809819748/unknown.png)</details> | [seagal](https://boards.dingoonity.org/gcw-releases/syobon-action-rc2/)
[methane](https://github.com/szymor/methane-sdl/releases/download/1.4.8-retrofw/methane.opk) | <details><summary>Super Methane Brothers</summary>![methane](https://upload.wikimedia.org/wikipedia/en/4/4b/Super_Methane_Bros_sm.png)</details> | [@szymor ](https://github.com/szymor/methane-sdl) 
[spout](https://github.com/retrofw/spout/releases/latest/download/spout.opk) | <details><summary>Spout</summary>![spout](https://user-images.githubusercontent.com/348516/72748154-385ce780-3b95-11ea-815d-122d44f04613.png)</details> | [@pingflood](https://github.com/retrofw/spout) 
[srb2](https://github.com/retrofw/srb2/releases/latest/download/srb2.opk) | <details><summary>Sonic Robo Blast 2</summary>![srb2](https://user-images.githubusercontent.com/348516/58577463-e4c01700-821c-11e9-94ca-07efa1e993b7.png)</details> | [@pingflood](https://github.com/retrofw/srb2)
[stransball2](https://github.com/retrofw/stransball2/releases/) | <details><summary>Super Transball 2</summary>![stransball2](https://user-images.githubusercontent.com/348516/58485661-d6013380-813a-11e9-8888-8e6606ef707f.png)</details> | [@pingflood](https://github.com/retrofw/stransball2)
[tamagochi](https://github.com/Poligraf/tamagochi/releases/download/1/tamagotchi.opk) | <details><summary>Tamagochi a pet simulator `Important - game is paused when game not running` </summary>![tamagochi](https://github.com/Poligraf/tamagochi/blob/main/Screenshot_2021-07-04_21-12-50.png)</details> | [@Poligraf](https://github.com/Poligraf/tamagochi)
[Tecnoballz](https://github.com/JORGETECH/tecnoballz/releases/download/v0.93.1-retrofw/tecnoballz-retrofw.opk) | <details><summary>A Breakout or Arkanoid like game with a lot of bonus stages</summary>![Tecnoballz](https://user-images.githubusercontent.com/14333377/113711524-543ea180-96e5-11eb-956b-0f7e3fdea737.png)</details> | [@JORGETECH](https://github.com/JORGETECH/tecnoballz)
[tk4](https://github.com/Poligraf/tk4-retrofw/releases/download/3/tk4.opk) | <details><summary>Tapan Kaikki 4 Bloodshed (Game that inspired Hotline Miami)</summary>![tk4](https://www.mobygames.com/images/shots/l/239574-the-ultimate-tapan-kaikki-dos-screenshot-starting-location.png)</details> | [@Poligraf](https://github.com/Poligraf/tk4-retrofw)
[vwordle](https://szymor.itch.io/vwordle) | <details><summary>VWordle</summary>![vwordle](https://img.itch.zone/aW1hZ2UvMTM5OTYwMi84MTU3MTMzLnBuZw==/347x500/%2BnggO8.png)</details> | [@szymor](https://szymor.itch.io/vwordle)
[yatka](https://github.com/szymor/yatka/releases) | Tetris (Yet Another Tetris Klone in Action) | [@szymor](https://github.com/szymor/yatka)
[thospital](https://github.com/Poligraf/thospital-retrofw/releases/tag/1) | <details><summary>Theme Hospital (CorsixTH)</summary>![thospital](https://upload.wikimedia.org/wikipedia/en/a/a3/ThemeHospital.gif)</details> | [@Poligraf](https://github.com/Poligraf/thospital-retrofw)
[triplane](https://github.com/Poligraf/triplane-retrofw/releases/download/1/triplane.opk) | <details><summary>Triplane Turmoil</summary>![triplane](https://upload.wikimedia.org/wikipedia/commons/2/28/Triplane_Turmoil_screenshot.png)</details> | [@Poligraf](https://github.com/Poligraf/triplane-retrofw) 
[tileworld](https://github.com/retrofw/tileworld/releases/latest/download/tileworld.opk) | <details><summary>Tile World</summary>![tileworld](https://user-images.githubusercontent.com/348516/58662303-41483280-8300-11e9-9a88-8d6f716e73e4.png)</details> | [@pingflood](https://github.com/retrofw/tileworld) 
[uqm](https://github.com/Poligraf/star-control-2_retrofw/releases/download/1/uqm.opk) | <details><summary>Star Control 2 (Ur-Quan Masters)</summary>![uqm](https://upload.wikimedia.org/wikipedia/en/2/2f/StarControl2_Entering_Sol_System.png)</details> | [@Poligraf](https://github.com/Poligraf/star-control-2_retrofw) 
[westernbar](https://github.com/retrofw/retrofw.github.io/releases/download/repack/westernbar.opk) | <details><summary>Western Bar</summary>![westernbar](https://cdn.discordapp.com/attachments/498186370821521408/754752336370466996/unknown.png)</details> | [@steward-fu](https://github.com/steward-fu)
[wolf3d](https://github.com/scooterpsu/wolf3d/releases) | <details><summary>Wolfenstein 3D and Spear of Destiny</summary>![wolf3d](https://user-images.githubusercontent.com/3433982/60550387-ce164f80-9cf5-11e9-9b7f-2cde41717c60.png)</details> | [@scooterpsu](https://github.com/scooterpsu/wolf3d) 
[worshipvector](https://github.com/retrofw/retrofw.github.io/releases/download/repack/worshipvector.opk) | <details><summary>Worship Vector</summary>![worshipvector](https://cdn.discordapp.com/attachments/498186370821521408/753106831139668028/unknown.png)</details> | [@JohnnyonFlame](https://github.com/JohnnyonFlame/Worship-Vector)
[vvvvvv](https://github.com/Poligraf/retrofw_junk/releases/download/jz4770/vvvvv.opk) | <details><summary>VVVVVV</summary>![vvvvvv](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/VVVVVV_-_The_Tomb_of_Mad_Carew.png/220px-VVVVVV_-_The_Tomb_of_Mad_Carew.png)</details> | [@Shaun+eggs+Poligraf](https://github.com/shauninman/VVVVVV)
[vorton](https://github.com/retrofw/retrofw.github.io/releases/download/repack/vorton.opk) | <details><summary>Vorton</summary>![vorton](https://cdn.discordapp.com/attachments/498186370821521408/753477113071403090/unknown.png)</details> | [dmitry_smagin](https://boards.dingoonity.org/gcw-releases/vorton/)
[wizznic](https://github.com/retrofw/wizznic/releases/tag/latest)| <details><summary>Wizznic</summary>![wizznic](https://user-images.githubusercontent.com/348516/58565044-6c4d5c00-8204-11e9-8a90-61fab87ee2b9.png)</details> | 
[xcom](https://github.com/Poligraf/OXCE-retrofw/releases/tag/4) | <details><summary>Xcom</summary>![xcom](https://upload.wikimedia.org/wikipedia/en/7/71/Xcom2.png)</details> | [@Poligraf](https://github.com/Poligraf/OXCE-retrofw) 
[xrick](https://github.com/scooterpsu/xrick/releases/download/latest/xrick.opk) | <details><summary>xRick (Rick Dangerous)</summary>![xrick](https://user-images.githubusercontent.com/3433982/71449597-ece22580-271d-11ea-8a14-46bbc746e4ed.png)</details> | [@scooterpsu](https://github.com/scooterpsu/xrick) 
[xump](https://github.com/retrofw/retrofw.github.io/releases/download/repack/xump.opk) | <details><summary>Xump</summary>![xump](https://cdn.discordapp.com/attachments/498186370821521408/757301209874038874/xump-screenshot-3_thumb.png)</details> | [Retro Guru](http://www.retroguru.com/xump/) 
[zelda_roth](https://github.com/retrofw/zelda_roth/releases/latest/download/zelda_roth.opk) | <details><summary>The Legend of Zelda - Return of the Hylian</summary>![zelda_roth](https://user-images.githubusercontent.com/348516/72750195-e9b24c00-3b9a-11ea-85b9-643044912a28.png)</details>| [@pingflood](https://github.com/retrofw/zelda_roth) 
[zelda_nq](https://github.com/retrofw/retrofw.github.io/releases/download/repack/zelda_nq.opk) | <details><summary>The Legend of Zelda - Navi's Quest</summary>![zelda_nq](https://cdn.discordapp.com/attachments/498186370821521408/753478182098960464/unknown.png)</details> | [Gab1975](https://boards.dingoonity.org/gcw-releases/zelda-nsq/)
