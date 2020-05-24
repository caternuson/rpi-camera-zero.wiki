## Install
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install samba samba-common-bin
```

## Config
**/etc/samba/smb.conf**
```
[share_name]
Comment = Pi shared folder
Path = /home/pi
Browseable = yes
Writeable = Yes
only guest = no
create mask = 0777
directory mask = 0777
Public = yes
Guest ok = yes
```

also set samba password
```
sudo smbpasswd -a pi
```

## Restart
```
sudo service smbd restart
```