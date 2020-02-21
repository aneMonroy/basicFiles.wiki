# SET DATE
To set date manually, without internet access use one of the following command

       $sudo date -s "Thu Aug  9 21:31:26 2012"
       $sudo date -s '2014-12-25 12:34:56'

# NEW VNC KEYS
Useful to set new keys in case of img copy. Reboot pi after.

     $ sudo vncserver-x11-generatekeys force
     $ sudo systemctl restart vncserver-x11-serviced.service
     $ sudo rm /etc/ssh7ssh_host*
     $ sudo dpkg-reconfigure openssh-server

# AUTOSTART APPS 
File in which is configured the application or program to autostart

     $ sudo nano /etc/xdg/lxsession/LXDE-pi/autostart

add at the end of file something like

    @python3 /home/pi/path/to_file.py

# DISABLE SCREEN SLEEP
In command line and use autostart to add the following:
 
     @xset s off
     @xset -dpms

