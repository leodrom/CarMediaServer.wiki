More detailed information about host name configuration:
(http://www.howtogeek.com/167195/how-to-change-your-raspberry-pi-or-other-linux-devices-hostname/)[http://www.howtogeek.com/167195/how-to-change-your-raspberry-pi-or-other-linux-devices-hostname/]

To setup hostname we need to change two files:


[/etc/hostname](https://github.com/leodrom/CarMediaServer/blob/master/etc/hostname)
```sh
sudo nano /etc/hostname
```

```sh
CarMedia
```

[/etc/hosts](https://github.com/leodrom/CarMediaServer/blob/master/etc/hosts)

```sh
sudo nano /etc/hosts 
```

```sh
127.0.0.1	localhost
::1		localhost ip6-localhost ip6-loopback
ff02::1		ip6-allnodes
ff02::2		ip6-allrouters

127.0.1.1	CarMedia
```

<br>

reboot your rasperry pi
```sh
sudo reboot
```