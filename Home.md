Welcome to the PhotoBooth wiki!

# Instalation of Raspberry Pi 2

**Requirements**

* 1 Raspberry 2 model 4
* 1 8GB MicroSD
* 1 Cardreader to read/write the MicroSD on a pc
* 1 UTP cable
* 1 windows laptop 
* 1 USB mouse
* 1 USB keyboard
* 1 HDMI cable + screen
* Win32

**Download and write the Raspian Linux image**

Download the latest version of [Raspian](http://www.raspberrypi.org/downloads/). 

_We used RASPBIAN_

_Debian Wheezy |_
_Version:February 2015 |_
_Release date:2015-02-16 |_
_Kernel version:3.18 _

To write the .img file we need [Win32 Disk Imager](http://sourceforge.net/projects/win32diskiWmager/files/latest/download). 
Now unpack the Raspian compressed file. You will find an .IMG file.
Open Win32 Disk Imager and locate the .IMG file with it. Now select your MicroSD and press write. (Add screenshots)

**Boot the Pi**
* Plug the UTP cable in
* Plug the HDMI cable in
* Plug the USB keyboard in
* Plug the USB mouse in

**Boot the Pi headless**
*download [Bitvise SSH Client](http://dl.bitvise.com/BvSshClient-Inst.exe).
1. Host: "Your IP address.
2. Port: "22"
3. Enter the username "pi"
4. Choose password at Initial method and typ your password "raspberry"

When you are booted. you see this (voeg screenshot toe///

Press on Expand filesystem so the space on your MicroSD is all usable.
Go to Internationalization Options and change the keyboard layout. (find right way to do it.)
Hit oke and reboot.
Now Type sudo apt-get update.
After that type sudo apt-get upgrade.

Now you can 







