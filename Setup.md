# SD write

Add to /boot/config:

    enable_uart=1

    dtoverlay=pl360
    #,ldo_pin=17,nrst_pin=19,irq_pin=12 <- uncomment for different pins

# Setup

sudo passwd pi

In raspi-config:

1. WiFi
2. SSH

Run apt upgrade and reboot for latest kernel

# Samba

    sudo apt install samba samba-common-bin
    sudo mkdir -m 1777 /share
    sudo nano /etc/samba/smb.conf

Add:

```
[global]
security = user
encrypt passwords = true
guest account = nobody
[share]
Comment = Pi shared folder
Path = /share
Browseable = yes
Writeable = yes
only guest = no
create mask = 0777
directory mask = 0777
Public = yes
```

Run

    sudo smbpasswd -a pi

# PLC

```
cd /share
git clone git@github.com:Delsian/ethplc.git
cd ethplc
sudo -s
apt install raspberrypi-kernel-headers
make
make install
make dts
modprobe ethplc
reboot
```

# tcpdump

    sudo apt install tcpdump
