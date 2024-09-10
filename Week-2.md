## Lab 2-1 Subnet Design

### User EXEC mode
To enter this mode use `enable` or `en`

### Global configuration mode

To enter this mode use `configure terminal` or `conf t`

### Save running config 

`copy run start`

### Creating VLANS on a switch

To enter a specific vlan you can run `vlan x`
Router(config-vlan)# name <your vlan name>

### Configuring ports

Entering into a port configuration `interface FastEthernetX/X`

Setting the mode `switchport mode access` 0r `switchport mode trunk`

Specify the VLAN for an access port 
`Router(config-port)# switchport access vlan X`

To allow multiple vlans at once
`switchport trunk allowed vlan 10, 20, 30`

### configuring interfaces using ranges
`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`

`(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)`

### Enable routing
`(config)ip routing (turns on routing on multilayer switches)`

`(config)interface vlan 100 (brings you into vlan interface config mode)`

`(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)`

NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan
