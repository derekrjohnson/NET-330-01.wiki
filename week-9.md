# OSPF 
### Usage

<p>Configure the networks for directly adjacent routers</p>
<p>network [network address] [available hosts in subnet] area [area code]</p>

```
router(config)# router ospf 1 (ospf group number)
router(config-router)# network 10.17.40.0 0.0.0.255 area 0
router(config-router)# network 10.17.1.32 0.0.0.3 area 0
router(config-router)# network 10.17.1.20 0.0.0.3 area 0
router(config-router)# network 10.17.1.0 0.0.0.7 area 0
router(config-router)# network 10.17.20.0 0.0.0.255 area 0
```