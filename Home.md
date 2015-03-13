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
* Win32 Disk Imager

**Download and write the Raspian Linux image**

Download the latest version of [Raspian](http://www.raspberrypi.org/downloads/). 

_We used RASPBIAN:_
_Debian Wheezy|_
_Version:February 2015|_
_Release date:2015-02-16|_
_Kernel version:3.18_

To write the .img file on the Raspberry Pi we need [Win32 Disk Imager](http://sourceforge.net/projects/win32diskiWmager/files/latest/download). 

* Unpack the Raspian compressed .img file.
* Open Win32 Disk Imager 
* Locate the .IMG file with it. (Step 1)
* select your MicroSD.          (Step 2)
* Press write.                  (Step 3)

![Win32DiskImager](http://i60.tinypic.com/3022q6a.png)

***
## Boot Raspberry Pi
### Option A:

**Boot Raspberry Pi with Cables**

* Plug the UTP cable in.

* Plug the HDMI cable in.

* Plug the USB keyboard in.

* Plug the USB mouse in.

* Boot the Raspberry Pi.

### Option B:

**Boot the Pi headless**

Download [Bitvise SSH Client](http://dl.bitvise.com/BvSshClient-Inst.exe).

1. Host: "Your IP address" (Step 1)
2. Port: "22"              (Step 2)
3. Enter username "pi"     (Step 3)
4. Choose "password"         (Step 4)
5. Typ "raspberry"         (Step 5)

![Bitvise](http://i57.tinypic.com/2eba0kw.png)

***
## Setting up Raspberry Pi

When you are booted. you'll see this: ![raspi-config](http://i59.tinypic.com/jv13y1.png)

* Press on "Expand filesystem" (so the space on your MicroSD is all usable.)

* Go to "Internationalization Options" and change the keyboard layout. (find right way to do it i get eror.)

* Hit "oke" and "reboot"

**Updating & Upgrading packages**

* Now type `sudo apt-get update`

* After that type `sudo apt-get upgrade`

**Install XRDP**

* Type `sudo apt-get install xrdp`

* When prompted hit "enter" or "y"

* Now open "remote Desktop Connection application" or "verbinding met extern bureaublad". (on the HOST Computer)

* Enter "ip address" 

![externe bureaublad](http://i61.tinypic.com/dm8q5h.png)

* Press "yes" when you get prompted about verification 

* Enter username: "pi" 

* Enter password: "raspberry"  **(Make sure keyboard layout is right)**

![XRDP](http://i62.tinypic.com/10zpr9l.png)

* Press "ok"

***

### Alternativly you can download VNC server. 

**Download tightvncserver**

* Type `sudo apt-get tightvncserver`

* Type `vncserver` to start the server. (The first time it will ask for password.)

* Download [VNC Viewer](http://www.tightvnc.com/download/2.7.10/tightvnc-2.7.10-setup-64bit.msi)

* Enter "Ip address" followed with `:1` (default)

![tightVNC](http://i57.tinypic.com/f4jhow.png)

* Press "Connect"

* Enter passwoord: "Raspberry" 

![VNC Auth](http://i58.tinypic.com/25zr02q.png)

* Press "ok"

Now you are connected.

**optional**

Download autocutsel to be able to copy paste text from host to pi using VNC.

type in `sudo apt-get install autocutsel`

Then typ `nano /home/pi/.vnc/xstartup`

Then put `autocutsel -fork` in there and save.

It should look like this.

`#!/bin/sh`

`xrdb $HOME/.Xresources`

`xsetroot -solid grey`

`autocutsel -fork`

`#x-terminal-emulator -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &`

`#x-window-manager &`

`# Fix to make GNOME work`

`export XKL_XMODMAP_DISABLE=1`

`/etc/X11/Xsession`

Then reboot Raspberry Pi or restart the VNC server.

***

**Download Putty**

Download Putty for remote terminal (SSH)

First go to the raspi-config. 

* Type `sudo raspi-config`

* Click on "advanced set-up"

* Enable SSH (The should be enabled, but just in case)

* Enable SPI (this will make sure you can use the piface)

* Reboot the Raspberry Pi

* Open Putty 

* Choose SSH (step 1)

* Type in the ip of the Raspberry Pi (step 2)

* Choose port "22" (default) (step 3)

![Putty](http://i60.tinypic.com/29f5wyq.png)

Now you are able to enter the terminal just with putty.

***

**Download winSCP**

Download winSCP to be able to use FTP (SFTP).

Download [winSCP](http://winscp.net/download/winscp570setup.exe).

* Open winSCP

* Choose "SFTP" (Step 1)

* Enter "Ip address" (Step 2)

* Enter port "22" (default) (Step 3)

* Enter username: "pi"  (Step 4)

* Enter password: "raspberry"  (Step 5)

![WinSCP](http://i57.tinypic.com/2vtsbaa.png)

* Click on "Log In"

Now you can transfer files from the host to the pi.

![SFTP](http://i57.tinypic.com/13z4ch4.png)


***






