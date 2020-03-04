```
echo "171.64.116.130 hpcc-power9.stanford.edu" >> /etc/hosts
```

```
echo "10.1.1.1 hpcc-power9.localdomain hpcc-power9" >> /etc/hosts
```

```
perl -pi -e "s/SELINUX=enforcing/SELINUX=disabled/" /etc/selinux/config
```

```
perl -pi -e "s/DEFROUTE=yes/DEFROUTE=no/" /etc/sysconfig/network-scripts/ifcfg-enP2p1s0f0
```

```
reboot
```

```
systemctl disable firewalld
```

```
systemctl stop firewalld
```

```
systemctl enable ntpd.service
```

```
echo "server time.stanford.edu" >> /etc/ntp.conf
```

```
systemctl restart ntpd
```

```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```

```
wget https://raw.githubusercontent.com/xcat2/xcat-core/master/xCAT-server/share/xcat/tools/go-xcat -O - >/tmp/go-xcat
```

```
chmod +x /tmp/go-xcat
```

```
/tmp/go-xcat install
```

```
source /etc/profile.d/xcat.sh
```

```
chdef -t site dhcpinterfaces="xcatmn|enP2p1s0f0" 
```

```
wget http://archive.kernel.org/centos-vault/altarch/7.6.1810/isos/power9/CentOS-7-power9-Everything-1810.iso
```

```
copycds CentOS-7-power9-Everything-1810.iso
```

```
lsdef -t osimage
```

```
echo "export CHROOT=/install/netboot/centos7.6/ppc64le/compute/rootimg/" >> /root/.bashrc
```

```
genimage centos7.6-ppc64le-netboot-compute
```

```
yum-config-manager --installroot=$CHROOT --enable base
```

```
cp /etc/yum.repos.d/epel.repo $CHROOT/etc/yum.repos.d 
```

```
yum -y --installroot=$CHROOT install ntp 
```

```
yum -y --installroot=$CHROOT install kernel 
```

```
yum -y --installroot=$CHROOT install ipmitool
```

```
echo "10.1.1.1:/home /home nfs nfsvers=3,nodev,nosuid,noatime 0 0" >> $CHROOT/etc/fstab
```

```
exportfs -a
```

```
systemctl restart nfs-server
```

```
systemctl enable nfs-server
```

```
chroot $CHROOT systemctl enable ntpd 
```

```
echo "server 10.1.1.1" >> $CHROOT/etc/ntp.conf
```

```
mkdir -p /install/custom/netboot
```

```
chdef -t osimage -o  centos7.6-ppc64le-netboot-compute synclists="/install/custom/netboot/compute.synclist" 
```

```
echo "/etc/passwd -> /etc/passwd" > /install/custom/netboot/compute.synclist
```

```
echo "/etc/group -> /etc/group" >> /install/custom/netboot/compute.synclist 
```

```
echo "/etc/shadow -> /etc/shadow" >> /install/custom/netboot/compute.synclist 
```

```
packimage centos7.6-ppc64le-netboot-compute
```

```
mkdef -t node power9-compute-1 groups=compute,all ip=10.1.1.10 mac=70:e2:84:14:2b:cc netboot=petitboot \ arch=ppc64le bmc=10.1.1.11 bmcpassword=0penBmc \ mgt=ipmi serialport=0 serialspeed=115200
```

```
chdef -t site domain=hpcc-power9.stanford.edu
```

```
makehosts
```

```
makenetworks
```

```
makedhcp -n
```

```
makedns -n
```

```
systemctl enable dhcpd.service
```

```
systemctl start dhcpd
```

```
nodeset compute osimage=centos7.6-ppc64le-netboot-compute
```

```
yum -y install ipmitool
```

```
rpower compute reset
```

```
yum -y --installroot=$CHROOT install nano yum yum-utils
```
