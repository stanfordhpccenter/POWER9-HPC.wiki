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

**CUDA**
install development tools on compute node so can compile?
yes
need to install specific glibc version in order for the compiler to work correctly (2.17-260-el6-ppc64le)
for some reason, after installing development tools and glibc correct version, /usr/include doesn't show up on the actual compute node, but it's visible on the chroot environment
```

```

**INFINIBAND**
```
yum --installroot=$CHROOT groupinstall "Infiniband Support"

yum groupinstall "Infiniband Support"

yum --installroot=$CHROOT install infiniband-diags perftest gperf
yum install infiniband-diags perftest gperf

systemctl enable rdma.service
chroot $CHROOT systemctl enable rdma.service
opensm service also needs to be enabled on restart
```

https://www.ibm.com/support/knowledgecenter/en/SS5SF7_1.7.0/navigation/wmlce_setupRHEL.html#wmlce_setupRHEL__rhelos_repo

https://xcat-docs.readthedocs.io/en/stable/advanced/gpu/nvidia/osimage/rhels.html

https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#abstract

steps taken:
- install kernel-devel, kernel, kernel-tools, kernel-headers, kernel-tools-libs, kernel-bootstrapper from this source (matches kernel version) (http://137.138.120.95/centos-altarch/7/os/power9/Packages/) to the chroot environment
- $ sudo cp /lib/udev/rules.d/40-redhat.rules /etc/udev/rules.d 
$ sudo sed -i 's/SUBSYSTEM!="memory",.*GOTO="memory_hotplug_end"/SUBSYSTEM=="*", GOTO="memory_hotplug_end"/' /etc/udev/rules.d/40-redhat.rules
- cp /opt/xcat/share/xcat/netboot/rh/compute.rhels7.ppc64le.postinstall /install/custom/netboot/compute.postinstall
- add /install/postscripts/cuda_power9_setup to the end of compute.postinstall
- chdef -t osimage centos7.6-ppc64le-netboot-compute postinstall=/install/custom/netboot/compute.postinstall
- add the correct repo from https://www.nvidia.com/content/DriverDownload-March2009/confirmation.php?url=/tesla/440.33.01/nvidia-driver-local-repo-rhel7-440.33.01-1.0-1.ppc64le.rpm&lang=us&type=Tesla to both the chroot environment via yum and the local machine
- yum install nvidia-driver-latest-dkms  to the chroot environment
- chroot $CHROOT systemctl enable nvidia-persistenced