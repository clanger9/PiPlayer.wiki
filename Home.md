This is a quick guide to making an OpenHome/AirPlay receiver using a Raspberry Pi. To follow this guide, you don't need to know how to use Linux. Just follow everything here carefully and it should work.

# Stuff you need 
* Raspberry Pi Model B £25-30 
* WiFi dongle £5 
* 8GB SD card £8 
* 1A USB PSU £5-10 

You'll also need the following to do the initial setup:
* HDMI cable £2-5 
* USB Mouse & keyboard £10-15 

You can find all the above on eBay, or just buy the whole lot in a [kit from Maplin](http://www.maplin.co.uk/p/model-b-raspberry-pi-advanced-kit-with-wireless-keyboard-n34qg).
![Maplin kit](http://www.factbucket.com/IMG_1107.jpg)
 
In addition, you'll need a suitable DAC, amplifier and speakers. I went for [these](http://audioengineusa.com/Store/Powered-Speaker-Systems/A2-plus-W-Powered-Desktop-Speakers) integrated speakers. They sound brilliant in a small room or study. 

# Stuff you need to know 
Your wireless network ID and password 

# Hardware setup 
1. Unpack the Raspberry Pi kit
2. If you bought a complete starter kit, just pop the pre-formatted SD card in. If not, install Raspian Wheezy Linux onto the card first by following [these instructions](http://www.instructables.com/id/How-to-install-Rasbian-Wheezy-on-the-Raspberry-P/). 
3. Plug in the WiFi dongle, TV, power supply, keyboard & mouse. In the Maplin kit, the USB keyboard dongle is hidden in the keyboard under a small hatch.  
![Initial connections to Raspberry Pi](http://www.factbucket.com/IMG_1106.jpg)
4. Switch the power on and you should see it boot up
![Initial boot](http://www.factbucket.com/IMG_1108.jpg)
5. When the desktop appears, switch the keyboard on (blue light) & check it works. If not, press the 'connect' button on the back. If there is no light, connect it to the charger. 
 
# Setting up the Linux operating system 
## Get connected 
Menu -> Preferences -> WiFi Configuration. Should show 'wlan0' in Adapter. If not there, wireless isn't working. I had to put another dongle in from my set top box, which worked fine. Click 'Scan', double-click on your wireless network ID and put your wireless password in the 'PSK' box. 
Start Epiphany browser (globe icon), enter www.google.com and check you are online. 
![Now we're online](http://www.factbucket.com/IMG_1109.jpg)

## Update Linux 
Next update the operating system to the latest version. Start LXTerminal (black screen icon), type in 'sudo apt-get update && sudo apt-get upgrade'. Let it complete the upgrade (can take a while - at least 30 minutes). You should reboot your Pi after the upgrade is finished. 
## Configure Linux 
Enter the following command
    sudo raspi-config
From the menu system
    sudo swapoff -a 
    sudo dd if=/dev/zero of=/var/swap bs=1M count=100 
Enable USB sound as default 
    sudo nano /etc/modprobe.d/alsa-base.conf 
    # options snd-usb-audio index=-2 
    options snd-usb-audio nrpacks=1 
    sudo su 
    echo -n performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor 
    exit 
 
# Set up the media player software
## Install mpd 
    sudo apt-get install mpd 
    sudo nano /etc/mpd.conf 
Add group "audio" 
Comment out sample rate etc 
    audio_buffer_size "2048" 
    buffer_before_play "10%" 

## Install MediaPlayer 
Now we need to get Pete's MediaPlayer software. Go to  
https://github.com/PeteManchester/MediaPlayer and click on the 'Download ZIP' button on the right. 
When it's finished downloading, the Xarchiver window will pop up. On the left pane of that window, go to MediaPlayer-master/com.upnp.mediaplayer/download/release 
On the right pane, double-click on MediaPlayer.zip 
Right click on the mediaplayer folder that appears in the right pane and select Extract 
Change the Extract to path to /home/pi and click Extract. You now have MediaPlayer installed in /home/pi/mediaplayer  
    nano mediaplayer/app.properties 
Change mediaplayer_friendly_name from "Default" to something more descriptive e.g. "MediaPlayer" 
Change web port to 80 
Change mediaplayer_enable_avTransport from true to false. 
Install with 
    sudo install -m 755 -T mediaplayer.init /etc/init.d/mediaplayer 
    sudo install -m 755 -T mediaplayer.sh /usr/local/bin/mediaplayer 
    sudo insserv mediaplayer 

## Add to Bonjour 
Install avahi daemon: 
    sudo apt-get install libnss-mdns 
 
    sudo nano /etc/avahi/services/http.service  
with content: 
    <service-group> 
        <name replace-wildcards="yes">%h</name> 
        <service> 
            <type>_http._tcp</type> 
            <port>80</port> 
            <txt-record>path=/home/pi/mediaplayer/web</txt-record> 
        </service> 
    </service-group>  
 
    sudo reboot 
 
That's it!. You can stream to the device over Songcast (using Kinsky or Kazoo) or AirPlay (from iThings) 
You can access the web configuration screen via http://raspberrypi.local 
 
Options 
 
Change the web address/host name 
 
Configure remotely from another computer 
  
    ssh pi@raspberrypi.local 

Password: raspberry 
 
 
Sources: 
https://github.com/PeteManchester/MediaPlayer/wiki/Install-Raspberry-Pi 
https://github.com/guussie/PiDS/wiki/01.-Digital-Streamer-based-on-a-Raspberry-Pi-and-the-openHome-mediaplayer 
 