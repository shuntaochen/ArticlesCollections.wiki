1. Centos failed to start lsb when starting network.service
```
ip addr show
vi /etc/sysconfig/network-scripts/ifcfg-ens33
#add HWADDR=mac address seen from previous command
service network restart
#if want to use dhcp and bridged network, should annotate all static ip related lines, and change bootproto to dhcp other than static, and also, device line is needed, at last restart network service
```