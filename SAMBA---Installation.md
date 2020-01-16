Samba is available in Raspbian's standar software repositories.

     $sudo apt-get update
     $sudo apt-get upgrade
     $sudo apt-get install samba samba-common-bin

Create a shared directory on Pi, can be anywhere. The command sets the sticky bit (1) to help prevent from being accidentally deleted and gives everyone read/write/execute(777) permission

    $ sudo mkdir -m 1777 /sharedFolder
# Configuring

Configuration is done in smb.conf file.

    $ sudo nano /etc/damba/smb.conf

Add the following at the end of file

     [share]
     Comment = Pi shared Folder
     Path = /sharedFolder
     Browseable = yes
     Writeable = yes
     only guest = no
     create mask = 0777
     directory mask = 0777
     Public = yes
     Guest ok = yes

Anyone will be able to read, write, execute files in the share either by logging in as samba user or guest, if guest not allowed omit the guest ok = yes line.

# Create a user and start samba
Set a samba password, not the same as the pi password but could reuse it. Set password as prompted

     $ sudo smbpasswd -a pi

Finally restart Samba:

     $ sudo /etc/init.d/samba restart
     $ sudo /etc/init.d/smbd restart

Samba will start automatically whenever pi is powered