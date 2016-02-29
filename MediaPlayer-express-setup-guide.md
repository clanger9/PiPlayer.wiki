This is a quick guide to making a WiFi OpenHome/AirPlay receiver using a Raspberry Pi. 

The solution described here isn't a replacement for a top-quality Linn DS system. The Raspberry Pi will probably struggle with ultra-high bitrate audio (especially over USB) and it's never going to be audiophile grade. What it gives you is a cheap, wi-fi connected streamer that integrates nicely with a Linn system. You get similar features to Linn DS streamers, i.e synchronised multi-room playback, streaming from your music library, internet radio and AirPlay, all controllable from Kinsky or Kazoo. It is ideal for situations where a Linn DS might be overkill.

To follow this guide, you don't need to know how to use Linux. You do need to be able to use a mouse and type things in correctly. Don't worry, it'll be fine :-)

## Acknowledgements
This page was put together using information from [PeteManchester](https://github.com/PeteManchester)'s excellent [MediaPlayer site](https://github.com/PeteManchester/MediaPlayer/wiki/Install-Raspberry-Pi) and [guussie](https://github.com/guussie)'s very helpful [MediaPlayer configuration guide](https://github.com/guussie/PiDS/wiki/01.-Digital-Streamer-based-on-a-Raspberry-Pi-and-the-openHome-mediaplayer). If you find this guide useful, please give them the credit. Finally, thanks to [Linn](http://linn.co.uk) for open-sourcing their [OpenHome protocol](http://www.openhome.org) while making some [awesome](http://www.linn.co.uk/systems/technology/exakt) hifi gear.

## Stuff you need 
* A Raspberry Pi (probably Model B or newer) for £25-30 
* A USB WiFi dongle for around £5 
* An 8GB SD card for around £8 
* A 1A USB power supply for £5-10 

You should also have the following on hand to make the initial setup easier:
* An HDMI cable (£2-5) 
* A wired or wireless USB Mouse & keyboard (£10-15)

You can find all the above on eBay, or just buy the whole lot in a [kit from Maplin](http://www.maplin.co.uk/p/model-b-raspberry-pi-advanced-kit-with-wireless-keyboard-n34qg).
![Maplin kit](http://www.factbucket.com/IMG_1107.jpg)
 
If you want the cheapest possible solution, just plug a set of computer speakers into the headphone socket on the Raspberry Pi. For something that sounds a little better, you'll need a suitable DAC, amplifier and speakers. I went for [AudioEngine A2+](http://audioengineusa.com/Store/Powered-Speaker-Systems/A2-plus-W-Powered-Desktop-Speakers) integrated speakers. They sound brilliant in a small room or study. For something a bit more hi-fi, a [Class T amplifier](https://en.wikipedia.org/wiki/Class-T_amplifier) like a [Topping Vx1](http://www.tpdz.net/en/products/vx1/index.htm) is ideal, as it combines the DAC and amplifier functions into one unit. Most (but not all) USB DACs will work with Linux. It's probably a good idea to check [this list](https://volumio.org/forum/usb-dac-compatibility-list-t2151.html) or [this one](http://www.ap-linux.com/documentation/supported-dacs/) before buying anything expensive.

## Stuff you need to know 
We're going to be connecting over WiFi, so you'll need to know your WiFi network ID and your WiFi password.

## Hardware setup 
1. Unpack the Raspberry Pi kit
2. If you bought a complete starter kit, just pop the SD card in. If not, download and install Raspian Debian Wheezy onto the card first by following [these instructions](https://www.raspberrypi.org/downloads). 
3. Plug in the USB WiFi dongle, HDMI cable to the TV, micro USB cable to the power supply and USB keyboard & mouse. In the Maplin kit, the wireless USB keyboard dongle is hidden in the keyboard under a small hatch. The Maplin keyboard is rechargeable, so if you're not sure whether or not it is fully charged, you should connect it to the spare outlet on the power supply now. Don't plug in your DAC and speakers just yet.
![Initial connections to Raspberry Pi](http://www.factbucket.com/IMG_1106.jpg)
4. Switch the power on and you should see it boot up.
![Initial boot](http://www.factbucket.com/IMG_1108.jpg)
5. When the graphical desktop appears, switch the keyboard on (blue light) & check it works. If not, press the 'connect' button on the back. If there is no light, make sure it's connected to the power supply.
6. If the desktop doesn't start automatically, start it now by typing the following command at the command prompt, followed by Enter:

    `startx`
 
## Setting up the Debian operating system
### Find your way around the desktop
There's menu bar at the top of the screen from which you can start commonly-used programs. 
We'll be using Epiphany Web Browser ![Epiphany Web Browser](http://www.factbucket.com/epiphany.png) and LXTerminal ![LXTerminal](http://www.factbucket.com/terminal.png).

First though, we need to set up WiFi. 

### Get connected 
1. Click on Menu -> Preferences -> WiFi Configuration. It should show 'Adapter: wlan0' at the top. That means your WiFi dongle has been recognised and is working.
2. Click the 'Scan' button and a list of available WiFi networks will appear.
3. Double-click on your wireless network ID and put your WiFi password in the 'PSK' box. 
4. Click the Epiphany Web Browser icon on the menu bar. When the browser window appears, enter [www.google.com](http://www.google.com) in the Address bar and check you are online. 
![Now we're online](http://www.factbucket.com/IMG_1109.jpg)

Now that you're connected over WiFi, it would be a good idea to go to this very page in the web browser. Enter [goo.gl/h4vXtq](https://goo.gl/h4vXtq) into the Address bar and this page should appear. Now you can copy (Ctrl + c) and paste (Ctrl + v) the various commands instead of typing them. Much easier!

### Update Debian 
First, update the operating system to the latest version. Click the LXTerminal icon on the menu bar. This opens up a command terminal. All of the rest of this guide will involve typing (or copying and pasting) commands into this terminal. You'll be a natural by the end of this guide, trust me.

Type in (or copy & paste) the following command into the terminal, followed by Enter:

    sudo apt-get update && sudo apt-get upgrade

Let it complete the upgrade. This will take a while - at least 30 minutes.

### Configure Debian 
First we need to tell the Pi about your country and locale. Enter the following command in the terminal:

    sudo raspi-config

This will start the configuration program. Choose `4 Internationalisation Options`. First choose `I1 Change Locale` and pick the right locale for your language and keyboard. Next choose `I2 Change Timezone` and pick the correct time zone. Now select `I3 Change Keyboard Layout`. Then select `<Finish>` to exit the configuration program.

We do not need a swapfile, so enter the following commands in terminal to disable it: 

    sudo swapoff -a
    sudo dd if=/dev/zero of=/var/swap bs=1M count=100

Now call up an editor to change the audio configuration:

    sudo nano /etc/modprobe.d/alsa-base.conf

In the editor, you can move the cursor with the arrow keys, type and delete text etc in same way as any other text editing program. Look for the following line:

    options snd-usb-audio index=-2

and change it to:
 
    # options snd-usb-audio index=-2

Now add the following line at the end of the file:

    options snd-usb-audio nrpacks=1

These changes ensure that the USB DAC or speakers will be used (if present) and also adjust the USB interface for best performance.

Exit the editor by pressing "Ctrl + x" then "y".

Finally, ensure the Pi always runs in 'performance' mode to reduce the chance of audio skipping. To do this, we need to add a line to the main startup script.

    sudo nano /etc/rc.local

Add the following line to the file just before the line that says 'exit 0':

    echo -n "performance" > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

Exit the editor by pressing "Ctrl + x" then "y". On the each reboot, this new setting will be applied to keep the Pi in performance mode.
 
## Set up the media player software
### Install [mpd](http://www.musicpd.org) 
Music Player Daemon (mpd) provides the service to play back audio streams on your Pi.

Install mpd with:

    sudo apt-get install mpd

Edit mpd's configuration file with:

    sudo nano /etc/mpd.conf

This is a long file and you'll need to scroll around to find all the following configuration options. Edit the file so it contains all of the the following:

    #state_file                "/var/lib/mpd/state"

    group "audio"              # uncommented to give mpd permission to access USB sound devices

    audio_output {
      type "alsa"
      name "My ALSA Device"
      device "hw:0,0"
      # format "44100:16:2"    # commented out so that mpd can choose its own sample rate
      # mixer_device "default" # commented out so that mpd can find the volume control
      # mixer_control "PCM"    # commented out so that mpd can find the volume control
      # mixer_index "0"        # commented out so that mpd can find the volume control
    }

    audio_buffer_size "2048"
    buffer_before_play "10%"

The above should work fine for more or less any USB DAC. The lines beginning with a # are 'commented out', meaning that mpd is free to chose its own defaults. Mostly, it gets things right, but sometimes it doesn't. For example, if you have a DAC like a [HifiBerry](https://www.hifiberry.com) that connects directly to the IO pins on the Pi, you might need to specify `mixer_control "Digital"` (without the #) to get the volume control to work. Similarly, a HifiBerry Amp+ seems to need `mixer_control "Master"`. Check the documentation that came with your DAC for the right settings.

Save the changes with Ctrl+x, y

### Install [MediaPlayer](https://github.com/PeteManchester/MediaPlayer) 
MediaPlayer provides the AirPlay and OpenHome services that are recognised by Linn and Apple audio sources.

Download the beta version of MediaPlayer with:

    wget -O ~/mediaplayer.zip https://goo.gl/f3x7ql 
    unzip ~/mediaplayer.zip

Note that I have used a shortened URL to make it easier to type. If you don't trust URL shorteners, the full URL for the beta version of the software is [https://github.com/PeteManchester/MediaPlayer/blob/master/com.upnp.mediaplayer/download/beta/mediaplayer.zip?raw=true](https://github.com/PeteManchester/MediaPlayer/blob/master/com.upnp.mediaplayer/download/beta/mediaplayer.zip?raw=true). Pete has fixed some issues in the scripts at the time of writing, so I recommend you get the beta version. You could always download it with a web browser, if you prefer. 
Either way, you now have a copy of the MediaPlayer software in `/home/pi/mediaplayer`  

Install the MediaPlayer startup scripts with: 

    sudo install -m 755 -T ~/mediaplayer/scripts/mediaplayer.init /etc/init.d/mediaplayer
    sudo install -m 755 -T ~/mediaplayer/scripts/mediaplayer.sh /usr/local/bin/mediaplayer
    sudo insserv mediaplayer

Make sure you get the _whole_ of the above lines - GitHub's Wiki seems to put them in a box that truncates the display text...

Edit MediaPlayer's configuration file with:

    nano ~/mediaplayer/app.properties

Look for the following configuration settings in the file and change them to:

    mediaplayer_friendly_name=MediaPlayer
    mediaplayer_startup_volume=50 
    mediaplayer_enable_avTransport=false 
    web_server_port=80

Save the changes with Ctrl+x, y

### Install the Bonjour service
Bonjour enables other computers on your network to easily find your Pi. The following steps allow you to access MediaPlayer's web page from your browser via [http://raspberrypi.local](http://raspberrypi.local) .

Install Bonjour with: 

    sudo apt-get install libnss-mdns

Edit Bonjour's configuration file with: 

    sudo nano /etc/avahi/services/http.service

The file is likely to be empty. Add the following lines:

    <service-group>
       <name replace-wildcards="yes">%h</name>
       <service>
          <type>_http._tcp</type>
          <port>80</port>
          <txt-record>path=/home/pi/mediaplayer/web</txt-record>
       </service>
    </service-group>   
 
Save the changes with Ctrl+x, y

Now reboot your Pi with:

    sudo reboot

That's it! 

* You can now unplug the keyboard and monitor and plug in your USB DAC and speakers.
* You can stream to the device over Songcast (using Kinsky or Kazoo) or AirPlay (from Apple devices) 
* You can access the web configuration screen via [http://raspberrypi.local](http://raspberrypi.local) 
 
## Optional extras 

### Configure remotely from another computer 
  
Once your Pi is up and running, you don't have to plug in the keyboard/mouse/TV to make further changes. On an Apple Mac, just open a Terminal window and enter the following command:

    ssh pi@raspberrypi.local

When it asks for a password, enter `raspberry`.

You can do something similar from a Windows machine with some [extra software](http://www.chiark.greenend.org.uk/~sgtatham/putty/).

If you are connecting with a European Apple Mac, you may be wondering _Where the heck is the # key??_ Hint: [hold down  Option and press 3](http://machash.com/mac-hash-key/). There it is. No, I don't know why it's not printed on the keyboard. Ask Apple.





 