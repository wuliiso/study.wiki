Welcome to the study wiki!

Install samba on Ubuntu, succeeded!.
1. sudo apt-get install samba samba-common
   1.1  mkdir /home/share
   1.2  chmod 777 /home/share
2. sudo cp /etc/samba/smb.conf /etc/samba/smb.save.conf
3. sudo vi /etc/samba/smb.conf
4. add the following lines:
   [share]
      path = /home/share
      available = yes
      public = yes
      browseable = yes
      writable =yes
5. restart samba:    sudo /etc/init.d/smbd restart
6. in windows type : //192. . . /share
7. if need password access, #public = yes
   7.1 touch /etc/samba/smbpasswd
   7.2 smbpasswd -a odoodev   #add a user 'odoodev'
   7.3 type in the password for this user
   7.4 restart samba



