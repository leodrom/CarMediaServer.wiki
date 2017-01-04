Standard RASPBIAN configuration does`t has support for hot/automation USB mount and unmount operation. We need to have functionality that allows to plug and unplug any USB data storages with media content.

For that functionality we need to install **usbmount** package and additionally **ntfs** support.

There is detailed information about installation and configuration of **usbmount** package:
[http://projpi.com/raspberry-pi-tips-and-hacks/raspberry-pi-automount-usb/](http://projpi.com/raspberry-pi-tips-and-hacks/raspberry-pi-automount-usb/)

**Step by step instruction**<br>

***Step 1. Install usbmount package***<br>
Enter the following command to install usbmount service:<br>
```sh
apt-get install usbmount
```
After installation you should get directory ***/media*** in root directory:

```sh
root@carmedia:/media# ls -l /
total 88

-rw-r--r--   1 root root    56 Jan  3 14:11 README.md
drwxr-xr-x   2 root root  4096 Nov 25 17:27 bin
drwxr-xr-x   4 root root 16384 Jan  1  1970 boot
drwxr-xr-x  14 root root  3280 Jan  4 21:48 dev
drwxr-xr-x  84 root root  4096 Jan  4 21:44 etc
drwxr-xr-x   3 root root  4096 Nov 25 17:24 home
drwxr-xr-x  17 root root  4096 Nov 25 17:30 lib
drwx------   2 root root 16384 Nov 25 17:55 lost+found
drwxr-xr-x  10 root root  4096 Jan  4 21:44 media
drwxr-xr-x   2 root root  4096 Nov 25 17:19 mnt
drwxr-xr-x   3 root root  4096 Nov 25 17:24 opt
dr-xr-xr-x 132 root root     0 Jan  1  1970 proc
drwx------   2 root root  4096 Jan  3 13:21 root
drwxr-xr-x  21 root root   740 Jan  4 21:45 run
drwxr-xr-x   2 root root  4096 Nov 25 17:31 sbin
drwxr-xr-x   2 root root  4096 Nov 25 17:19 srv
dr-xr-xr-x  12 root root     0 Jan  4 21:45 sys
drwxrwxrwt   7 root root  4096 Jan  4 21:17 tmp
drwxr-xr-x  10 root root  4096 Nov 25 17:19 usr
drwxr-xr-x  12 root root  4096 Jan  3 21:05 var
```
That directory contains list of usb mount points:

```sh
root@carmedia:/media# ls -l /media
total 32
lrwxrwxrwx 1 root root    4 Jan  4 21:44 usb -> usb0
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb0
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb1
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb2
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb3
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb4
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb5
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb6
drwxr-xr-x 2 root root 4096 Jan  4 21:44 usb7
```
Now you can check automount/unmout functionality. Just plugin any USB data storage into your Raspberry PI device. Partition should be mounted into one of the mount points in ***/media*** folder. For my system drive were mounted into ***/media/usb0***

```sh
root@carmedia:/media# ls -l /media/usb0
total 1568608
drwxr-xr-x 2 root root     32768 Aug  3 19:09 $RECYCLE.BIN
-rwxr-xr-x 1 root root 581067758 Dec 17  2013 Aladdin (1992) AV.mp4
-rwxr-xr-x 1 root root 424587575 Dec 17  2013 Aladdin 2 The Return Of Jafar (1994) AV.mp4
-rwxr-xr-x 1 root root 600324542 Jan  6  2016 Aladdin.1992.BDRip-AVC.mp4
drwxr-xr-x 5 root root     32768 Aug  5 12:50 PLEX
drwxr-xr-x 2 root root     32768 Aug  3 19:07 System Volume Information
drwxr-xr-x 2 root root     32768 Aug 22 19:31 The Lord of the Rings The Fellowship of the Ring (2001)
drwxr-xr-x 2 root root     32768 Aug 22 19:31 The Lord of the Rings The Return of the King (2003)
drwxr-xr-x 2 root root     32768 Aug 22 19:31 The Lord of the Rings The Two Towers (2002)
drwxr-xr-x 2 root root     32768 Aug 22 19:31 The Secret World of Arrietty (2010)
```

***Step 2. Setting up NTFS support***<br>
Default RASPBIAN configuration does not provides **NTFS** support. We need to install ntfs file system driver. Please execute command in your terminal:
```sh
sudo apt-get install ntfs-3g
```

[TODO: Need to check usb mount/unmount functionality]


***Step 2. Constant mount point for PLEX repository***<br>
PLEX Server needs to have permanent link to PLEX storage. With the default configuration of **usbmount** we can not guarantee that PLEX data storage will be mounted to the same directory every time. How we could detect that our drive is a PLEX video database? We can assign for the volume PLEX label. Volume PLEX label will play role of the special mark that will notice our Car Media Server that this drive contains Plex video database.

For the implementation of that functionality we need to create scrip that will be executed every time when plug new usb device. That script should read volume label and if volume label will be equal to **PLEX** then script creates constant link **/media/PLEX**. That link will be used by **PLEX** server as an entry point for database. 

Please create script 
```
/etc/usbmount/mount.d/01_create_label_symlink
```
and assign to that script execution flag
```
chmod +x /etc/usbmount/mount.d/01_create_label_symlink
```   
[/etc/usbmount/mount.d/01_create_label_symlink](https://github.com/leodrom/CarMediaServer/blob/master/etc/usbmount/mount.d/01_create_label_symlink) 

```sh
#!/bin/sh
####################
# Car Media Server #
####################

set -e

 
# Exit if device or mountpoint is empty.
test -z "$UM_DEVICE" && test -z "$UM_MOUNTPOINT" && exit 0
 
# get volume label name
label=`blkid -s LABEL -o value $UM_DEVICE`
 
echo $label

# Looking for device with the PLEX label. If PLEX label detected then we create symlink
if [ "$label"=='PLEX' ]; then
  ln -sf "$UM_MOUNTPOINT" "/media/PLEX"
fi

exit 0
```

There is you can find more detailed information about **mount** and **unmount** modification procedure:
[https://esite.ch/2014/04/mounting-external-usb-drives-automatically-to-its-label/](https://esite.ch/2014/04/mounting-external-usb-drives-automatically-to-its-label/)  