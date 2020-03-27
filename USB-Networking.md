## Setup
RetroFW 2.0 supports simple networking over USB. Connecting to a PC with the device on, and choosing Charger, will enable the USB Ethernet gadget.

It may just work without any configuration, as it uses the [APIA](https://www.webopedia.com/TERM/A/APIPA.html) IP range. RetroFW sets itself to 169.254.1.1, and seeing that your PC may choose one similar (169.254.1.X). If that's the case, the below should just work.

If you are unable to telnet in, you may need to set an IP for the new network connection.

Windows:
1. Go to Network Connections. 
1. Right-click the connection that says "USB Ethernet/RNDIS Gadget" and go to Properties.
1. Click Internet Protocol Version 4 and hit the Properties button.
1. Select "use the following IP address" and in the IP address field put 169.254.1.2. 
1. Use 255.255.255.0 for the subnet mask. 
1. Hit Ok.

Linux (Tested on MX Linux with XFCE):
1. Go to Advanced Network Configurations in system settings.
1. Double click on the most recently plugged wired connection interface.
1. Go to the IPv4 tab
1. Add a new static address
1. Set 169.254.1.2 as address, 255.255.255.0 as mask and leave Gateway empty.
1. Click on Save.

## Telnet

Once you're properly connected, open a console/command prompt and type `telnet 169.254.1.1`. When prompted enter `root` as the user, and you're in. All of this should work while using the device, and does not require you to be in the menu.

Windows 10 doesn't install the telnet client by default, install it by following this [guide](https://www.technipages.com/windows-10-enable-telnet).

Capturing in-game screenshots: 
1. `cd /media/mmcblk1p1/` - switch to external SD card (or save them wherever).
1. `fbgrab whatever.png` - will save a screenshot named whatever.png.

## FTP

FTP also works via this connection. Any client should work, I recommend [FileZilla](https://filezilla-project.org/).

IP: 169.254.1.1
Port: 21
Username: root