Detailed information about SD card image deployment for RasperryPi: <br> [https://www.raspberrypi.org/documentation/installation/installing-images/README.md](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

**Step by step instruction**<br><br>
*Step 1:*<br> 
Ensure that you have inserted the SD Card, that you wish to clone, into the SD Card reader of your Mac. If your Mac does not have an internal SD Card reader, you will need to plug in an external SD Card reader via a USB socket.

2. Run terminal
3. Get disk list by command `sudo diskutil list`

```
    /dev/disk3 (internal, physical):
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:     FDisk_partition_scheme                        *15.8 GB    disk3
       1:             Windows_FAT_32 boot                    66.1 MB    disk3s1
       2:                      Linux                         15.7 GB    disk3s2  
```
4. Unmount SD card `sudo diskutil unmountDisk /dev/disk3`
5. Write image to SD card `sudo dd bs=1m if=./2016-11-25-raspbian-jessie-lite.img of=/dev/rdisk3`
