### Configure inside outside ports

```
interface FastEthernet0/0
 ip nat inside
!
interface Serial0/0/0
 ip nat outside
```

### Assign access group to a port
```
interface FastEthernet0/0
 ip access-group 1 in
```

### Configure router interfaces
```
interface fe 0/0 
  ip address 192.168.0.1 255.255.255.0

interface serial 0/0/0 
  ip address 30.0.0.1 255.0.0.0
```
### Configure routing
```ip route 0.0.0.0 0.0.0.0 30.0.0.2```
### Create address pool named test
```ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0```
### Create an access list that defines which internal IP's can use the public ip pool test
```access-list 1 permit 192.168.0.0 0.0.0.255```
### assign pool and access rule
```ip nat inside source list 1 pool test overload```
Overload states that the IP can be used by many (up to 64,000) clients.
### show ip nat translations
```show ip nat translations```
