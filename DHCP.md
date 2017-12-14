# Linux - Booting

## Boot Scenarios
* Boot device is the eMMC or NAND flash provided on the module. U-Boot, kernel and rootfs are stored on the boot medium. The U-Boot enviroment in our images in set for this scenarios.
* Boot device is a SD card. U-Boot, kernel and rootfs are stored on the boot medium.
The strapping pins have to be set accordingly (Colibri T20/T30 only).
* By chaning the U-Boot enviroment the storage location of the kernel and rootfs can be changed to something different than the boot device.
* The kernel can be loaded from eMMC/NAND flash, SD card, USB memory stick or a TFTP server.
* The rootfs can be on eMMC/NAND flash, SD card, USB memory stick or a NFS server.

### Common Combinations
* Everything on eMMC/NAND flash -> Regular production and testing use.
* Everything on SD card -> When you want to change between different OS', i.e. WinCE on eMMC/NAND flash, Linux on SD card (Colibri T20/T30 only).
* U-Boot on eMMC/NAND flash, kernel and rootfs on SD card -> When you want to change between different kernels/rootfs'.
* U-Boot on eMMC/NAND flash, kernel from TFTP and rootfs from NFS -> During kernel and application development and debugging.

### Initramfs
`waiting for testing`

## U-Boot
### Console
U-Boot's console is available on the primary aka Full Function (FF) UART aka UART1 on Apalis resp.
* The Iris or Ixora boards route this UART through a TTL to RS232 converter to a header.

While U-Boot's console output is also visible on the parallel RGB display (and with the carrier boards RAMDAC on VGA, not supported on Apalis/Colibri T30 so far) a USB keyboard directly connected to the module does not work as of yet.
### Enviroment Variables
```
u-boot >> setenv fdt_addr_r '0x12000000'
u-boot >> setenv fdt_high '0xffffffff'
u-boot >> setenv initrd_high '0xffffffff'
u-boot >> kernel_addr_r '0x11000000'
u-boot >> ramdisk_addr_r '0x12000000'
```
[U-Boot Variables for TFTP/NFS Boot]()

See note about the MAC address (ethaddr) at the end of this article.
The module's IP address used for TFTP client, the IP address of the TFTP server, the MAC address:
```
u-boot >> ipaddr=192.168.10.2
u-boot >> serverip=192.168.10.1
u-boot >> ethaddr=00:14:2d:48:8a:58 (same as in DHCP configuration)
```


`waiting for adding a content`

#### Resetting the Enviroment to the Defaults
```
u-boot >> env default -f -a
## Resetting to default Enviroment
u-boot >> saveenv
```

#### Creating a New or Changing an Existing Variables
```
u-boot >> setenv xxx 'yyy'
u-boot >> saveenv
Saving Enviroment to NAND...
Erasing Nand...
Erasing at 0xe0000 -- 100% complete.
Writing to Nand... done
```

### Booting Methods
#### U-Boot on eMMC/NAND Flash, Kernel and Rootfs on SD card
Create on your Linux PC a SD card with a `MBR` partition formatted for `fat32` on 1st partition and `ext3` on the 2nd partition.
```
user@host:$ sudo parted /dev/mmcblk0 mklabel msdos
user@host:$ sudo parted /dev/mmcblk0 mkpart primary 1 2GB
user@host:$ sudo parted /dev/mmcblk0 mkpart primary 2GB -1

user@host:$ sudo mkfs.vfat -F 32 -n "KERNEL" /dev/mmcblk0p1
user@host:$ sudo mkfs.ext3 /dev/mmcblk0p2 -L Rootfs

user@host:$ sudo mkdir /media/user/kernel
user@host:$ sudo mkdir /media/user/rootfs

user@host:$ mount /dev/mmcblk0p1 /media/user/kernel
user@host:$ mount /dev/mmcblk0p2 /media/user/rootfs
```
Copy kernel, device tree files and rootfs dictionary to the SD card.
`imx6q-apalis-ixora-v1.1.dtb is so important to Ixora v1.1a Carrier Board.`
```
user@host:$ sudo cp /.../arch/arm/boot/uImage /media/user/kernel/uImage
user@host:$ sudo cp /.../arch/arm/boot/dts/imx6q-apalis-ixora-v1.1.dtb /media/user/imx6q-apalis-ixora-v1.1.dtb
user@host:$ sudo cp -Ppr /.../rootfs/* /media/user/rootfs
```



Put the card into your Ixora v1.1a Carrier Board with Apalis iMX.6, connect a terminal and boot to the U-Boot prompt.
Change the U-Boot enviroment so that it loads kernel and rootfs from SD card.

```
u-boot >> printenv sdargs
u-boot >> setenv sdargs 'ip=off root=/dev/mmcblk1p2 rw, noatime rootfstype=ext3 rootwait'
u-boot >> setenv sdboot 'run setup; setenv bootargs ${defargs} ${sdargs} ${setupargs} ${vidargs};\
echo Booting from SD card in 8-bit slot ...; run sddtbload; load mmc 1:1 ${kernel_addr_r} ${boot_file} && run fdt_fixup && bootm ${kernel_addr_r} ${dtbparam}'
u-boot >> setenv sddtbload 'setenv dtbparam; load mmc 1:1 ${fdt_addr_r} ${fdt_file} && setenv dtbparam "-${fdt_addr_r}" && true'
u-boot >> saveenv
u-boot >> run sdboot
```

#### U-Boot on eMMC/NAND Flash, Kernel from TFTP and Rootfs from NFS
Install and configure a DHCP, TFTP and NFS server on your development workstation as explained here.
* U-Boot obtains the IP address and the name of the file containing the kernel from the DHCP server.
* U-Boot loads the kernel from the TFTP server with 'serverip' address.
* U-Boot sets the kernel's commandline so that the kernel mounts the rootfs from a NFS server.
* Linux uses DHCP again to get an IP address and the root-path arguments.
* Linux tries to mount the NFS root file system using the root-path.

##### INSTALL DHCP Server

Install and configure a DHCP server
For Ubuntu install DHCP server with the following command:
```
user@host:$ sudo apt install isc-dhcp-server
```
More information about isc-dhcp-server can be found [here](https://help.ubuntu.com/community/isc-dhcp-server)

Edit the DHCP configuration file specifying IP addresses and Ethernet interface (check ip link for the available interfaces). Make sure to choose a network interface which is connected to the module only to avoid disturbing the company network with a rogue DHCP server.
```
user@host:$ sudo vim /etc/dhcp/dhcpd.conf
```
Example of DHCP configuration
```
# dhcpd.conf

# option definitions common to all served networks...
option domain-name "apalis.net";
option domain-name-servers ns1.apalis.net;

default-lease-time 600;
max-lease-time 7200;

# Use this to enable / disable dynamic dns updates globally.
ddns-update-style none;

# Use this to send dhcp log messages to a different log file (you also
# have to hack syslog.conf to complete the redirection).
log-facility local7;

subnet 192.168.10.0 netmask 255.255.255.0 {
        default-lease-time              86400;
        max-lease-time                  86400;
        option broadcast-address        192.168.10.255;
        option domain-name              "apalis.net";
        option domain-name-servers      ns1.apalis.net;
        option ip-forwarding            off;
        option routers                  192.168.10.1;
        option subnet-mask              255.255.255.0;
        interface                       enp1s0;
        range                           192.168.10.1 192.168.10.10;
}
#MAC address dependent IP assignment, used for the toradex target device
host eval {
        filename                        "uImage";
        fixed-address                   192.168.10.2;
        hardware ethernet               00:14:2d:49:79:2c;
        next-server                     192.168.10.1;
        option host-name                "apalis";
        option root-path                "192.168.10.1:/srv/nfs,wsize=1024,rsize=1024,v3";
}
```
Example of **root-path for NFSv4**
```
        option root-path                "rootfs,v4,tcp,clientaddr=0.0.0.0";
```
Note that ‘host eval’ field is used for NFS boot. More information [here](https://developer.toradex.com/knowledge-base/linux-booting#UBoot_on_eMMCNAND_Flash_Kernel_from_TFTP_and_Rootfs_from_NFS).

[Start and Stop DHCP Service]()

For Ubuntu use:
```
user@host:$ sudo service isc-dhcp-server start
user@host:$ sudo service isc-dhcp-server stop
```
After saving changes to file dhcpd.conf, restart the service.

Note: For NFSv4, rootfs as given above is relative to the root path which is where exports has the option "fsid=root" set (see below).

[Test DHCP Client in U-Boot]()
```
u-boot >> dhcp
BOOTP broadcast 1
*** Unhandled DHCP Option in OFFER/ACK:19
*** Unhandled DHCP Option in OFFER/ACK:19
DHCP client bound to address 192.168.10.2(10ms)
Using FEC device
TFTP from server 192.168.10.1; our IP address is 192.168.10.2
Filename 'uImage'.
Load address: 0x12000000
Loading:##############################

done
```
**Take care to only answer DHCP requests originating from your development network card.** You won't make friends by providing addresses to clients on your corporate network!

##### INSTALL TFTP Server
To download files to the module, the Trivial File Transfer Protocol (TFTP) is used. U-Boot provides a TFTP Client, therefor the development host need to run a TFTP server.

For Ubuntu, install TFTP Server with the following command:
```
user@host:$ sudo apt install tftpd-hpa
```
Configure the following file as needed:
```
user@host:$ sudo vim /etc/default/tftpd-hpa
```
Example of TFTP configuration
```
# /etc/default/tftpd-hpa

TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/srv/tftp"
TFTP_ADDRESS="[::]:69"
TFTP_OPTIONS="--secure"
```
[Start and Stop TFTP Service]()
```
user@host:$ sudo service tftpd-hpa stop
user@host:$ sudo service tftpd-hpa start
```
To reload the configuration use:
```
user@host:$ sudo service tftpd-hpa force-reload
```
More information about TFTP installation on Ubuntu can be found here.

Create the directory /srv/tftp and change the group as follows:
```
user@host:$ sudo mkdir -p /srv/tftp/
user@host:$ sudo chown -R :nogroup /srv/tftp/
```


##### INSTALL NFS Server
For Ubuntu, install nfs server with the command:
```
user@host:$ sudo apt-get install nfs-kernel-server
```
[NFSv3 Configuration]()

Create an export configuration:
```
#/etc/exports
/srv/nfs/rootfs 192.168.10.2(no_root_squash,no_subtree_check,rw)
```
[NFSv4 Configuration]()

Create an export configuration:
```
#/etc/exports
/srv/nfs 192.168.10.1/24(no_root_squash,no_subtree_check,rw,fsid=root)
```
[Apply Configuration]()

Start/restart the relevant daemons e.g. on Ubuntu:
```
user@host:$ sudo service nfs-kernel-server restart
```
More information on NFS configuration for Ubuntu can be found [here](http://www.krizna.com/ubuntu/setup-nfs-server-ubuntu-14-04/).

##### Routing: Connect the Developer Network to the Internet
If you want to connect your developer network to the Internet do the following steps on your development workstation:

**Enable IP forwarding** `waiting for APPLY`

```
user@host:$ sudo sysctl -w net.ipv4.ip_forward=1
```
or
```
user@host:$ sudo bash -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
```
**Create new iptables Rule**
```
user@host:$ sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```
or
```
user@host:$ sudo iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 192.168.1.56
```
NOTE: eth0 is connected towards the Internet and 192.168.1.56 is the IP address of that interface. NOTE: Search for the keywords NAT and masquerade in your distributions documentation for distro specific information.

[Prepare Kernel and rootfs]()
**TFTP**

Copy the kernel and if applicable the device-tree to the tftp directory. Make sure that the kernel file name matches with the filename field you specified in the DHCP configuration and the device tree name with the name configured in U-Boot.
```
user@host:$ sudo cp -Ppr /path to kernel/uImage* /srv/tftp/
user@host:$ sudo cp -Ppr /path to kernel/*.dtb /srv/tftp/
```
**NFS**

Copy the rootfs to /srv/nfs/rootfs (while preserving symlinks, timestamps..)
```
user@host:$ sudo cp -Ppr /path to image/rootfs/* /srv/nfs/
```

[Restart the Servers]()

After configuration changes and when changing the served NFS files the servers need to be restarted:
e.g. on Ubuntu: mk@ubuntu: ~ $ sudo service isc-dhcp-server restart; sudo service tftpd-hpa restart; sudo service nfs-kernel-server restart

Change the U-Boot enviroment so that it loads kernel and rootfs from SD card.
```
u-boot >> setenv nfsargs 'ip=:::::eth0:on root=/dev/nfs rw'
u-boot >> setenv nfsboot 'run setup; setenv bootargs ${defargs} ${nfsargs} ${setupargs} ${vidargs};\
echo Booting via DHCP/TFTP/NFS...; run nfsdtbload; dhcp ${kernel_addr_r} && run fdt_fixup && bootm ${kernel_addr_r} ${dtbparam}'
u-boot >> setenv nfsdtbload 'setenv dtbparam; tftp ${fdt_addr_r} ${fdt_file} && setenv dtbparam " - ${fdt_addr_r}" && true'
u-boot >> saveenv
```


**Booting**
stop in U-Boot and then:
```
u-boot >> run nfsboot
```
to make this the default boot option:
```
u-boot >> setenv bootcmd 'run nfsboot'
u-boot >> saveenv
```

### Reference
---
Using DHCP Client in U-Boot for Loading Linux Images via Network
https://www.emcraft.com/som/using-dhcp
Toradex/uboot-toradex/.../apalis_imx6.h
http://git.toradex.com/cgit/u-boot-toradex.git/tree/include/configs/apalis_imx6.h?h=2015.04-toradex-next#n225
