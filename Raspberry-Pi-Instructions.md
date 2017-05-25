## install jessie on raspberry pi and amend settings

* burn image or etch .zip to SD card <https://www.etcher.io/>
* boot raspberry ...
* `sudo raspi-config` - go to advanced options and select update
* enable VNC (in raspi-config)
* set gpu_mem to `192` via the desktop environment or edit in `/boot/config.txt`

## how to solve problem with mounting a usb drive:

* `lsusb` - should do the trick
* if not then ..
* mounting usb
  - `ls /dev/`
  - `sudo mkdir /media/usb`
  - `sudo mount -t vfat -o uid=pi,gid=pi /dev/sda1 /media/usb`
  - `ls /media/usb`

## shutdown.py for raspberry pi

* use the following python script
```python
#!/bin/python
import RPi.GPIO as GPIO
import os
pin= 3
GPIO.setmode(GPIO.BCM)
GPIO.setup(pin, GPIO.IN)
try:
    GPIO.wait_for_edge(pin, GPIO.FALLING)
    os.system("sudo halt -p")
except:
    pass
GPIO.cleanup()
```

* then edit crontab
  - `crontab -e`
  - #and add the following…
  - `@reboot python /home/pi/shutdown.py`

## rsync to copy over

run this on osx. it will copy the folder VTM to a raspberry pi and put it in /home/pi/SCClasses. if the files are already there it will only copy over any changes.

`rsync -av --delete --exclude='.git/' --exclude='.DS_Store' -e ssh VTM pi@raspberrypi.local:SCClasses`

use `-nav` to dry-run (the -n flag will make rsync just list what files will be overwritten/deleted).

## additional

### if needed.. build and include sc3-plugins on raspberry pi
* if not already done, install cmake
  - `sudo apt-get update && sudo apt-get upgrade`
  - then `sudo apt-get install cmake`
* see <https://github.com/redFrik/supercolliderStandaloneRPI2/blob/master/BUILDING_NOTES.md>
  - `git clone --recursive git://github.com/supercollider/supercollider --depth 1`
  - `git clone --recursive https://github.com/supercollider/sc3-plugins.git --depth 1`
  - `cd sc3-plugins`
  - `mkdir build && cd build`
  - `export CC=/usr/bin/gcc-4.8`
  - `export CXX=/usr/bin/g++-4.8`
  - `cmake -L -DCMAKE_BUILD_TYPE="Release" -DCMAKE_C_FLAGS="-march=armv7-a -mtune=cortex-a8 -mfloat-abi=hard -mfpu=neon"`
  - `-DCMAKE_CXX_FLAGS="-march=armv7-a -mtune=cortex-a8 -mfloat-abi=hard -mfpu=neon" -DSC_PATH=../../supercollider/`
  - `-DCMAKE_INSTALL_PREFIX=~/supercolliderStandaloneRPI2/share/user/Extensions/sc3-plugins ..`
  - `make -j 4` leave out flag ~~-j 4~~ on single core rpi models _(zero,1,2)_
  - `sudo make install`
  - `cd ~/supercolliderStandaloneRPI2/share/system/Extensions/`
  - `sudo chown -R pi SC3plugins`
  - `sudo chgrp -R pi SC3plugins`
  - `mkdir SC3plugins/bin`
  - `mv SC3plugins/lib/SuperCollider/plugins/*.so SC3plugins/bin/`
  - `mv SC3plugins/share/SuperCollider/Extensions/SC3plugins/* SC3plugins/`
  - `rm -rf SC3plugins/lib`
  - `rm -rf SC3plugins/share`
  - `rm -rf SC3plugins/local`


### keep sc alive script

an example of how to set up a python script that monitor and restart supercollider if it stop sending osc (if it crashed)

* install pyosc if needed
  - `pip install pyosc --pre`
* make the below script start at bootup
  - `@reboot cd /home/pi/supercolliderStandaloneRPI2 && python surveillance.py`
* save the following python code as '/home/pi/supercolliderStandaloneRPI2/surveillance.py'

```python
#!/usr/bin/env python

#a script for checking if sc is alive
#send it an osc message once every x second
#else sc + jack will be forcefully restarted

#first install pyosc with this command...
#   pip install pyosc --pre

import subprocess
from time import sleep
from threading import Thread
from OSC import OSCServer

TIMEOUT= 30     #in seconds
OSCPORT= 50005  #network port

def oscInput(addr, tags, stuff, source):
       global received
       received= True
def timeout(): #called when no osc message received for x seconds
       subprocess.call(['pkill', 'sclang'])
       subprocess.call(['pkill', 'scsynth'])
       subprocess.call(['pkill', 'jackd'])
       p= subprocess.Popen(['xvfb-run', './autostart.sh'])

server= OSCServer(('0.0.0.0', OSCPORT)) #receive from everywhere on port x
server.addDefaultHandlers() #for dealing with unmatched messages
server.addMsgHandler('/alive', oscInput)
server_thread= Thread(target= server.serve_forever)
server_thread.start()
print server
received= True

try:
       while received:
               received= False
               sleep(TIMEOUT)
               if not received:
                       print 'timeout!!!!'
                       timeout()
                       received= True
except KeyboardInterrupt:
       print 'closing'
server.close()
server_thread.join()
print 'done'
```

then from sc do something like this to send a keep alive message from sclang

```supercollider
Routine.run({
	inf.do{
		NetAddr("127.0.0.1", 50005).sendMsg(\alive);
		25.wait;  //25 seconds
	};
});
```

or let scsynth send the keep alive message via sclang like this

```supercollider
(
SynthDef(\alive, {var dur= 25; SendReply.kr(Impulse.kr(1/dur), '/alive', 1)}).play;  //dur in seconds
OSCdef(\alive, {|msg| NetAddr("127.0.0.1", 50005).sendMsg(\alive)}, \alive);
)
```