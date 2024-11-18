# BGP Tech Journal

## Customer CO setup;
```
Router# enable
Router(config)# conf T
Router(config-router)# router bgp 5132
Router(config-router)# neighbor 192.168.4.1 remote-as 2054
Router(config-router)# network 10.200.24.0 mask 255.255.255.0

Router(config)# int fa0/0
Router(config-if)#ip address 192.168.4.2 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit

Router(config)# int fa0/1
Router(config)# conf T
Router(config-if)#ip address 10.200.24.1 255.255.255.0
Router(config-if)#no shut
Router(config-if)#exit
```

## Partner CO setup;
```
Router# enable
Router(config)# conf T
Router(config-router)# router bgp 34908
Router(config-router)# neighbor 192.168.4.1 remote-as 2054
Router(config-router)# network 10.15.6.0 mask 255.255.255.0

Router(config)# int fa0/0
Router(config-if)#ip address 192.168.3.2 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit

Router(config)# int fa0/1
Router(config)# conf T
Router(config-if)#ip address 10.15.6.1 255.255.255.0
Router(config-if)#no shut
Router(config-if)#exit
```

## Pacific ISP Setup;

```
Router# enable
Router(config)# conf T
Router(config-router)# router bgp 2054
Router(config-router)# neighbor 192.168.3.2 remote-as 34908
Router(config-router)# neighbor 192.168.4.2 remote-as 5132
Router(config-router)# neighbor 192.168.1.1 remote-as 1010

Router(config)# int fa0/0
Router(config-if)#ip address 192.168.3.1 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit

Router(config)# int fa0/1
Router(config-if)#ip address 192.168.4.1 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit

Router(config)# int fa0/2
Router(config-if)#ip address 192.168.1.2 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit
```

## Vermont ISP
```
Router# enable
Router(config)# conf T
Router(config-router)# router bgp 1010
Router(config-router)# neighbor 192.168.1.2 remote-as 2054
Router(config-router)# neighbor 192.168.2.2 remote-as 3033

Router(config)# int fa0/0
Router(config-if)#ip address 192.168.2.1 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit

Router(config)# int fa0/1
Router(config-if)#ip address 192.168.1.1 255.255.255.252
Router(config-if)#no shut
Router(config-if)#exit
```

## BTV Router

```
Router(config)#int fa0/1
Router(config-if)#ip address 192.168.2.2 255.255.255.252
Router(config-if)# no shut
Router(config-if)# exit
Router(config)#ip route 0.0.0.0 0.0.0.0 192.168.2.1
Router(config)#exit
Router#write memory
Router(config)#router ospf 1
Router(config-router)#default-information originate
Router(config-router)#exit
Router(config)#router bgp 3033
Router(config-router)#network 172.16.0.0 mask 255.255.255.0
Router(config-router)#network 172.16.10.0 mask 255.255.255.0
Router(config-router)#network 172.16.0.0 mask 255.255.255.252
Router(config-router)#neighbor 192.168.2.1 remote-as 1010
Router(config-router)#redistribute ospf 1
```

## Montreal router

```
#router ospf 1
#network 172.16.20.0 0.0.0.255 area 0
#network 172.16.0.0 0.0.0.255 area 0
```