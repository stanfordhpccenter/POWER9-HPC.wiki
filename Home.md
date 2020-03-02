Welcome to the POWER9-HPC wiki!

For those with experience setting up Intel clusters, using the OpenHPC repository and installing packages is a breeze. However, if you would like to use one of IBM's new POWER9 systems at your lab or company, the steps are a bit more complicated but the end result is fantastic performance.

In this article, I will cover everything from installing the OS to configuring open source software that is extremely useful in getting your HPC up and running smoothly.

# Table of Contents
1. [Introduction](#Introduction)
2. [Installing CentOS](#Installing_CentOS)
3. [Installing xCAT](#Installing_xCAT)

## Introduction
Our friends over at IBM lent the Stanford High Performance Computing Center a couple of incredible machines to test out. The master node (also functioning as a login node) is an IBM LC921 system while the AC921 will be our compute node.

While the systems came preinstalled with RHEL, at the HPCC we use open source software whenever possible, so we will be using CentOS 7 for this cluster.

As I went through the first tests with the LC921, I discovered that the CentOS 7.7 ISO provided through the official channels was not compatible with the machine. Thus, we will be using the 7.6 ISO to start, the OS can be updated to the latest version of CentOS 7 once the initial steps to install the OS are taken.

Before we do anything, make sure that both your master and compute nodes are plugged in and ready to go!

## Installing CentOS
The correct ISO can be installed from the Linux Kernel Archives. Navigate to [this directory](http://archive.kernel.org/centos-vault/altarch/7.6.1810/isos/power9/) and download `CentOS-7-power9-Everything-1810.iso` onto your local machine.

Once the download is complete, [burn it to a USB](https://linuxize.com/post/how-to-create-a-bootable-centos-7-usb-stick-on-linux/).

Ensure that the LC922 is powered off and plug the USB into an empty port. Start the machine, wait a few minutes, and Petitboot (the bootloader) will prompt you to exit the boot process. Proceed with this action, as we want to modify some boot parameters.

At the top of Petitboot, all the available boot options are listed. Using your navigation keys, scroll to the USB that you burned CentOS to. Once it is highlighted, hit `e` on your keyboard. Petitboot will enter a new interface, allowing you to edit the boot parameters.

At the top of your screen, information about the USB is displayed. Make sure to write the UUID of the device (in `0000-00-00-00-00-00` format) down for safekeeping. Navigate to the field where the boot parameters can be edited, and clear it. Now, replace it with the following (replace the UUID with the one for your USB).

```
ro inst.stage2=hd:UUID=0000-00-00-00-00-00 inst.graphical console=tty0 console=hvc0
```

Once the new boot parameters are entered correctly, save the information and return back to the Petitboot home page. Boot into the USB by navigating to its location on the listing and pressing `Enter`.

The machine will boot into the CentOS installer. Select the appropriate timezone and language. Under **Installation Destination**, click "I would like to make additional space available." Click "Done", and you are brought to a new screen. Make sure that the disk that you would like to install CentOS to is selected for installation. Click "Delete All" on the botton right, then click "Reclaim Space."

Under **Software Selection**, select GNOME Desktop on the left, and GNOME Applications, Compatibility Libraries, Development Tools, and Security Tools on the right. Of course if you would like to install additional software, feel free, the provided examples are the bare minimum necessary to get up and running.

If you would like to configure a network connection (local or internet), plug in the respective cables and you can configure the options under **Network and Hostname**. Be sure to choose the interfaces wisely, as these will be used during the node deployment process.

After all your settings are set the way you like, click "Begin Installation." The CentOS installer will prompt you to set a root password as well as credentials for one user. Make sure that the user is categorized as an administrator.

The installation process will take between 15 and 30 minutes. The computer will reboot and you may unplug the USB from the machine. Depending on how the boot order is configured in Petitboot, you may need to change the top of the device sequence to match the hard drive you installed CentOS on.

After the LC922 successfully boots up, you should be able to log in with the user you created.

## Installing xCAT

xCAT is software that allows you to manage the stateless deployment of nodes with ease. [Describe it more and say why it's important].

For the next commands, I will be using the following shortcuts to represent hostnames, IP addresses, and other information:

- efe
- fefe
- 

To get started with the installation process, log onto your new master node and run the following commands.

```bash
echo "MASTER_IP MASTER_HOSTNAME" >> /etc/hosts"
echo "LOCAL_IP LOCAL_HOSTNAME.localdomain LOCAL_HOSTNAME >> /etc/hosts"
```


xCAT relies on network protocols that your default firewall rules may prevent from working correctly. The firewall service on the master node must be disabled.

```bash
systemctl disable firewall
systemctl stop firewalld
reboot
```

Once your machine reboot and you can verify that the firewall is disabled by running `sestatus`, xCAT can be installed.

First, add the [EPEL repository](https://fedoraproject.org/wiki/EPEL):

```bash
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```

Now, using a script made by xCAT's creators, install the software:

```bash 
wget https://raw.githubusercontent.com/xcat2/xcat-core/master/xCAT-server/share/xcat/tools/go-xcat -O - >/tmp/go-xcat
chmod +x /tmp/go-xcat
```

Now, run the script:

```bash
/tmp/go-xcat install
```

Your HPC system will need to have an accurate clock throughout all nodes; enabling NTP on your machine and selecting an appropriate time server is an essential start of the process. If your institution has their own time server, I would recommend using that one, otherwise, using `time.nist.gov` is a safe bet.

```bash
systemctl enable ntpd.service
echo "server NTP_SERVER" >> /etc/ntp.conf"
echo systemctl restart ntpd
```
***

***
