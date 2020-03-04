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