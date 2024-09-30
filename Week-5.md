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
`'no ip address'` <br>