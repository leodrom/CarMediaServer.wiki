Detailed information about SD card image deployment for RasperryPi: <br> [https://www.raspberrypi.org/documentation/installation/installing-images/README.md](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

**Step by step instruction**<br>

***Step 1. Insert Your SD Card***<br>
Ensure that you have inserted the SD Card, that you wish to clone, into the SD Card reader of your Mac. If your Mac does not have an internal SD Card reader, you will need to plug in an external SD Card reader via a USB socket.

***Step 2. Locate Your SD Card***<br>
Open **Terminal** and enter the following command to locate your SD Card:<br>
```sh
sudo diskutil list
```
Identify your SD Card (look under NAME and SIZE to verify correct volume). In my example, the SD Card is **/dev/disk3**.

```sh
    /dev/disk3 (internal, physical):
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:     FDisk_partition_scheme                        *15.8 GB    disk3
       1:             Windows_FAT_32 boot                    66.1 MB    disk3s1
       2: 
```
***Step 3: Unmount SD card*** <br>
Open **Terminal** and enter the following command to locate your SD Card:<br>
```sh
sudo diskutil unmountDisk /dev/disk3
```

***Step 4: Deploy your SD card image*** <br>
Write image to SD card. In my example, **./2016-11-25-raspbian-jessie-lite.img** is an SD image file. Please pay attention that for the writing operation we use **/dev/rdisk3** instead of **/dev/disk3**. It a small trick that improve writing speed. With the "r" prefics we grant access to raw block device. <br> 
```sh
sudo dd bs=1m if=./2016-11-25-raspbian-jessie-lite.img of=/dev/rdisk3
```
