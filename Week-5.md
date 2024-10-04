### Specific issues with Lab 5-1
The DHCP server could ping the router, the endpoints could ping the router, the router could ping the endpoints, however the router could NOT ping the DHCP server.

**Cause**
Routing information is populated on the CORE switch acting as the router.
On the Data Center switch vlan1 had ip address information configured.
When two switches have IP information it can cause a conflict leading failed packets.

**Solution**
Removing the ip configuration for VLAN 1 on the Data Center switch resolved the issues. <br>
`enable` <br>
`conf t` <br>
`interface vlan 1` <br>
`no ip address` <br>

### Hospital Router
```
ip routing
vlan x
    <name>
interface vlan <x>
    ip address <address> <subnet mask>
interface <your trunk interface>
    switchport trunk allowed vlan x, y, z
```
We are initializing routing, creating the vlans in the database, setting the vlan interfaces for the correct default gateways, and configuring the trunk ports to connect to the other switches/routers.

### Configure north-core switch
```
vlan x
interface <trunk interface>
    switchport trunk allowed vlan x, y, z
```
We are adding the vlans and configuring the trunk port.

### Configure north wing edge switch
```
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
# configure trunk port similar to above
```

### Configure data center core switch
```
vlan 1
Connect data center core to router with access ports.
```

### Configure DHCP Server
[DHCP Pools](https://github.com/derekrjohnson/NET-330-01/wiki/Week-3#creating-dhcp-pools)

### Configure DNS
```
Create a records for your two servers
ns.station-number-word.com
```
