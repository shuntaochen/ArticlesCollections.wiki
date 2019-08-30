1. Centos failed to start lsb when starting network.service
```
ip addr show
vi /etc/sysconfig/network-scripts/ifcfg-ens33
#add HWADDR=mac address seen from previous command
service network restart
```