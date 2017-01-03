Detailed information about setting up RasperriPi as access point:<br>
[https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/overview](https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/overview)

We need to setup our RasperryPI as WiFi Access Point. Ethernet cable connection is required for that setup. 

**Step by step instruction**<br>

***Step 1. Setup and run your Raspberry***<br>
Connect your RaspberryPi to Ethernet network by cable. Access your Raspberry PI over Ethernet interface by **ssh**

***Step 2. Install hostapd software***<br>
We need to install **hostapd** software that will provide WiFi access point mode. Enter the following command to install hostapd:<br>
```sh
sudo apt-get update
sudo apt-get install hostapd
``` 
***Step 3. Install DHCP server***<br>
For client configuration we need to have DHCP server. If you don't have preinstalled DHCP server you need to install **isc-dhcp-server**
```sh
sudo apt-get install isc-dhcp-server
```  

***Step 4: Set up DHCP server***<br>
Next we will edit **/etc/dhcp/dhcpd.conf**, a file that sets up our DHCP server - this allows wifi connections to automatically get IP addresses, DNS, etc.

Run this command to edit the file
```sh
sudo nano /etc/dhcp/dhcpd.conf
```
Find the lines that say

[TODO: I don't know which DHCP server will be installed. Let's keep that issue as open issue ]

***Step 5: Configure DHCPD***<br>
In newer Raspian versions, interface configuration is handled by dhcpcd by default. We need to tell it to ignore **wlan0**, as we will be configuring it with a static IP address elsewhere. So open up the dhcpcd configuration file with 
```sh
sudo nano /etc/dhcpcd.conf
```
and add the following line to the bottom of the file:

```sh
denyinterfaces wlan0
``` 
Example: [/etc/dhcpd.conf](https://github.com/leodrom/CarMediaServer/blob/master/etc/network/interfaces)

***Step 6: Configure static IP address for WiFi interface***<br>
Now we need to configure our static IP. To do this open up the interface configuration file with sudo nano `/etc/network/interfaces` and edit the **wlan0** section so that it looks like this:
```sh
allow-hotplug wlan0
iface wlan0 inet static
  address 10.0.0.1
  netmask 255.255.255.0
```
Example: [/etc/network/interfaces](https://github.com/leodrom/CarMediaServer/blob/master/etc/network/interfaces)

***Step 7: Configure HOSTAPD***<br>
Next, we need to configure **hostapd**. Create a new configuration file with
```sh
 sudo nano /etc/hostapd/hostapd.conf
``` 
with the following contents:
``` sh
interface=wlan0
driver=nl80211
ssid=CarMedia
hw_mode=g
channel=1
macaddr_acl=0
```

Example: [/etc/hostapd/hostapd.conf](https://github.com/leodrom/CarMediaServer/blob/master/etc/hostapd/hostapd.conf)

We aren't quite done yet, because we also need to tell **hostapd** where to look for the ***config*** file when it starts up on boot. Open up the default configuration file with
```sh
 sudo nano /etc/default/hostapd
```
 and find the `line #DAEMON_CONF=""` and replace it with `DAEMON_CONF="/etc/hostapd/hostapd.conf"`.

Example: [/etc/default/hostapd] (https://github.com/leodrom/CarMediaServer/blob/master/etc/default/hostapd)

*** Time to check our WiFi Access point***<br>
Now we just need to start our **hostadp** services.

```sh
sudo service hostapd start 
``` 
Try to find WiFi network from other device. It everything was done in proper way then you should be able to discover network **CarPlay** and has an option to connect to that network without password& After connection your device should get IP address: `10.0.0.X` by CarMediaServer DHCP server.