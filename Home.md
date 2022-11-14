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

Create a user deployer with root permissions

Run the following on all the boxes. This allows us to use root privileges without needing a password which speeds up installation 

```
echo "deployer ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/deployer
chmod 0440 /etc/sudoers.d/deployer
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

### Disable SELinux

```
sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
```

### Configuring the **hosts **file

```
vim /etc/hosts
```
Add the following in all /etc/hosts file 

```
 192.168.8.150 mon 

 192.168.8.151 node1 

 192.168.8.152 admin

 192.168.8.153 node2
```
After saving the file you should be able to ping the other servers using their hostname

```
ping -c 5 mon
ping -c 5 node1
```
### SSH Configuration

This setup is to allow the admin node to execute setup on the other nodes

```
ssh deployer@admin
```
creates ssh keys for deployer

```
ssh-keygen
```
leave the password blank

Next create the ssh config file and add the below configuration 

```
vim ~/.ssh/config
```

```
Host admin
        Hostname admin
        User deployer
 
Host mon
        Hostname mon
        User deployer
 
Host node1
        Hostname node1
        User deployer
 
Host node2
        Hostname node2
        User deployer
```
enter the following to give permissions to the config file

```
sudo chmod 644 ~/.ssh/config
```
Execute the bellow commands to add the SSH key to the nodes
Enter your password for deployer when requested

```
ssh-keyscan node1 node2 mon client >> ~/.ssh/known_hosts
ssh-copy-id node1 
ssh-copy-id node2 
ssh-copy-id mon
ssh-copy-id client
```
Once this is done try `ssh node1` to test for success

### Firewall configuration

```
ssh deployer@admin
systemctl start firewalld
systemctl enable firewalld
```
Open ports 80, 2003, 4505 and 4506 then reload the firewall
```
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --zone=public --add-port=2003/tcp --permanent
sudo firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent
sudo firewall-cmd --reload
```
Next ssh to mon  and setup the firewall
```
ssh mon
sudo systemctl start firewalld
sudo systemctl enable firewalld
```
```
sudo firewall-cmd --zone=public --add-port=6789/tcp --permanent
sudo firewall-cmd --reload
```
Finally do the following on node1 and node2
```
ssh node1
sudo systemctl start firewalld
sudo systemctl enable firewalld

sudo firewall-cmd --zone=public --add-port=6800-7300/tcp --permanent
sudo firewall-cmd --reload
```

```
ssh node2
sudo systemctl start firewalld
sudo systemctl enable firewalld

sudo firewall-cmd --zone=public --add-port=6800-7300/tcp --permanent
sudo firewall-cmd --reload
```

### Configure Ceph Nodes
connect to node1 & node2 and run the following on each

```
ssh node1
sudo fdisk -l /dev/sdb
sudo parted -s /dev/sdb mklabel gpt mkpart primary xfs 0% 100%
sudo mkfs.xfs /dev/sdb -f
sudo blkid -o value -s TYPE /dev/sdb
```

```
ssh node2
sudo fdisk -l /dev/sdb
sudo parted -s /dev/sdb mklabel gpt mkpart primary xfs 0% 100%
sudo mkfs.xfs /dev/sdb -f
sudo blkid -o value -s TYPE /dev/sdb
```
### Build the Ceph Cluster

Download
```
ssh deployer@admin

sudo rpm -Uhv http://download.ceph.com/rpm-jewel/el7/noarch/ceph-release-1-1.el7.noarch.rpm
sudo yum update -y && sudo yum install ceph-deploy -y
```

```
```

```
```

```
```

```
```

```
```














