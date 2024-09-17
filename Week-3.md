### Creating DHCP Pools
Navigate to your DHCP server --> Services --> DHCP

1. Enable the service.
2. Specify a pool name.
3. Configure the default gateway for that pool/vlan.
4. Leave DNS Server alone.
5. Set start IP address to one after the gateway.
6. Configure the correct subnet mask for that vlan.
7. Set maximum number of users close to the full subnet range.
8. Leave tftp server and wlc address alone.
9. Click add for a new pool or save to update an existing one.

![image](https://github.com/user-attachments/assets/24a31426-b6eb-4db3-93e9-1cce9d6b9b16)

### Assigning IP Helper address
On the core switch acting as the router configure the following for each vlan.

east-core(config)# vlan "your vlan" <br>
east-core(config-vlan)# ip helper-address "address of dhcp server" <br>