There is more detailed information about SAMBA installation and configuration:<br>
[http://www.htpcguides.com/create-samba-share-raspberry-pi/](http://www.htpcguides.com/create-samba-share-raspberry-pi/)

We need to have SAMBA server on our Media Server. There are plenty of media clients such as VLC Windows Explorer and MAC Finder support sb network file sharing.

**Step by step instruction**<br>

***Step 1. Install SAMBA server***<br>
We need to install **samba** server and additional samba binaries utilities. Enter the following command to install samba server:<br>
```sh
sudo apt-get install samba samba-common-bin
```

***Step 2. Configure SAMBA shares***
Samba server has preinstalled configuration file `/etc/samba/smb.conf`. Before samba reconfiguration we need to create a backup of samba config
```sh
sudo cp -f /etc/samba/smb.conf /etc/samba/smb.conf.bak
``` 
[/etc/samba/smb.conf](https://github.com/leodrom/CarMediaServer/blob/master/etc/samba/smb.conf)
```
[global]
wins support = yes
workgroup = WORKGROUP
guest ok = yes
netbios name = CarMedia
#security = share
guest account = nobody
browseable = yes
security = user
map to guest = Bad Password

[www]
path = /var/www
writeable = yes
read only = no
browseable = yes
force user = pi
create mask = 0777
directory mask = 0777
guest ok = yes
```




