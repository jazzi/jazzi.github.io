---
layout: post
---

In FNNAS OS, once OVS closed, all connections to your NAS are broken, as the phisical ether interface bound to OVS already and not automatically released after OVS closing, you need to delete OVS bridge manually as below.

I just connect keyboard without monitor, it works as long as you type as below:

```
Enter (type Enter button once keyboard connected)

Input username, then Enter again

Input password, then Enter again

sudo ovs-vsctl del-br enp2s0-ovs, then Enter again
```

`enp2s0-ovs` could be something others, you can dig it out by `sudo ovs-vsctl list-br`, but I do not use monitor, so I guess it should be:

* enp2s0-ovs
* enp1s0-ovs
* enp3s0-ovs

That's for PCIe card, for board builtin cards, it should look like below:

* eno1-ovs
* eno2-ovs

Or traditionally

* eth0-ovs
* eth1-ovs

## Disable OVS

To disable OVS take control of you NAS again, just disable the service as below

`sudo systemctl disable openvswitch-swith`

## OVS recover automatically after deleting

According to the FN OS system, the OVS will be created automatically once deleted, to disable it we need to  disable the following services:

```
sudo systemctl stop openvswitch-switch
sudo systemctl disable openvswitch-switch

sudo systemctl stop ovs-vswitchd.service
sudo systemctl disable ovs-vswitchd.service

sudo systemctl stop ovsdb-server.service
sudo systemctl disable ovsdb-server.service
```

Then delete OVS bridge again as below:

`sudo ovs-vsctl del-br enp3s0-ovs # my active ovs`

Finally reboot and check the status as below:

```
sudo ovs-vsctl list-br # should no output
sudo systemctl status ovs-vswitchd.service # should be "inactive"
```
