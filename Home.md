### Description

* An Admin manager and two Ceph Nodes, 4 CentOS boxes total with an apache server on a distributed mount

### Build the following

*  Four CentOS 7 boxes one as an admin to do setup for the rest, mon is where the management software is located, and the two nodes, node1 & node2 contain the distributed mount

### Networking

* mon 192.168.8.150

* node1 192.168.8.151

* admin 192.168.8.152

* node2 192.168.8.153

Gateway is set to 192.168.8.1 and DNS is 8.8.8.8


### Setup

Run the following on all the boxes. This allows us to use root privileges without needing a password which speeds up installation 

```
echo "cephuser ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/cephuser
chmod 0440 /etc/sudoers.d/cephuser
sed -i s'/Defaults requiretty/#Defaults requiretty'/g /etc/sudoers

```

Next Install NTP to synchronize date and time across the nodes keeping them synched up

```
yum install -y ntp ntpdate ntp-doc
ntpdate 0.us.pool.ntp.org
hwclock --systohc
systemctl enable ntpd.service
systemctl start ntpd.service
```



```
yum install -y open-vm-tools
```





























