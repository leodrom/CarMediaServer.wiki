Detailed information about cloning the SD card Mac OS X<br>
[https://computers.tutsplus.com/articles/how-to-clone-raspberry-pi-sd-cards-using-the-command-line-in-os-x--mac-59911](https://computers.tutsplus.com/articles/how-to-clone-raspberry-pi-sd-cards-using-the-command-line-in-os-x--mac-59911)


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
***Step 4: Cloning Your SD Card*** <br>
In my example, my SD Card is /dev/disk3. In Terminal, enter the following command to create a disc image (.dmg) of your SD Card.<br>
```sh
sudo dd bs=1m if=/dev/rdisk3 of=./raspberrypi.img
```

Now, **raspberrypi.img** in the example above is large. You can compress it afterwards by zip archive application, but it’s more efficient to compress the file as you go. To do this, you use the Unix ‘pipe’ symbol, | , to route the output of dd not to a file but to the gzip utility:

```sh
sudo dd if=/dev/rdisk3 bs=1m | gzip > ./raspberrypi.img.gz
```

Re-flashing the SD card then becomes:
```sh
gzip -dc ./raspberrypi.img.gz | sudo dd of=/dev/rdisk3 bs=1m
```
