# Installation
Connect circuit, check pinout specific of RTC model. 

Allow i2c in interfaces
     
      $ sudo raspi-config 

Check if module is detected, table should appear with i2c number (normally x68)

     $ sudo i2cdetect -y 1

# Configuration
Complete the following commands:
     
     $ sudo modprobe rtc-ds1307
     $ sudo bash
     $ echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
     $ exit

Verify you have access to internet, will write pi's actual date and time to RTC and it must be updated.
     
     $ sudo hwclock -r

Will show a date and time very old like from 1999

     $ sudo hwclock -w
     $ sudo hwclock -r

Verify date and time is ok. Configure the modules and rc.local file to read from RTC everytime Pi is powered.

     $ sudo nano /et/modules

Add at the end of file
     
     rtc-ds1307

Open rc.local file

     $ sudo nano /etc/rc.local

Write before exit line
    
     echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
     sudo hwclock -s
     date
