## Introduction

## Setup the Topology

![](https://s32.postimg.org/7f1gl9xpx/image.png)

![](https://s32.postimg.org/tfmefn5rp/image.png)

![](https://s32.postimg.org/i4jqr9ywl/image.png)

![](https://s32.postimg.org/fbqj78yk5/image.png)

![](https://s32.postimg.org/x325lpdyt/s4_2.png)

![](https://s32.postimg.org/gtbzit3at/image.png)

![](https://s32.postimg.org/agwu8z08l/image.png)

![](https://s32.postimg.org/5wanu1gj9/image.png)

![](https://s32.postimg.org/nnma8hvxx/image.png)

![](https://s32.postimg.org/ev5bktat1/s9_2.png)

![](https://s32.postimg.org/dhia390xh/s10.png)

![](https://s32.postimg.org/7ulx5ryet/s11.png)

![](https://s32.postimg.org/4c9x9dxit/s12.png)

![](https://s32.postimg.org/4qb98zhmd/s13.png)

![](https://s32.postimg.org/3pb0jv0mt/s14.png)

![](https://s32.postimg.org/s7347r379/s16.png)

## Configure the DUT

Enable MPLS forwarding:
```
# modprobe mpls-router
# modprobe mpls-iptunnel
# echo 100000 > /proc/sys/net/mpls/platform_labels
# echo 1 > /proc/sys/net/mpls/conf/eth2/input
# echo 1 > /proc/sys/net/mpls/conf/eth3/input
# echo 1 > /proc/sys/net/mpls/conf/eth4/input
# echo 1 > /proc/sys/net/mpls/conf/eth5/input
```

Set up the interfaces:
```
# ifconfig eth2 10.1.0.1/16
# ifconfig eth3 10.2.0.1/16
# ifconfig eth4 10.3.0.1/16
# ifconfig eth5 10.4.0.1/16
# ip -4 addr add 172.16.255.100/32 dev lo
```

Edit /etc/quagga/ospfd.conf:
```
router ospf
 network 10.1.0.0/16 area 0.0.0.0
 network 10.2.0.0/16 area 0.0.0.0
 network 10.3.0.0/16 area 0.0.0.0
 network 10.4.0.0/16 area 0.0.0.0
 network 172.16.255.100/32 area 0.0.0.0
```

7 - Edit /etc/quagga/ldpd.conf:
```
mpls ldp
 router-id 172.16.255.100
 neighbor 192.168.1.20 password secret
 neighbor 192.168.1.19 password secret
 neighbor 192.168.1.18 password secret
 neighbor 192.168.1.17 password secret
 neighbor 192.168.1.16 password secret
 neighbor 192.168.1.15 password secret
 neighbor 192.168.1.14 password secret
 neighbor 192.168.1.13 password secret
 neighbor 192.168.1.12 password secret
 neighbor 192.168.1.11 password secret
 neighbor 192.168.1.10 password secret
 neighbor 192.168.1.9 password secret
 neighbor 192.168.1.8 password secret
 neighbor 192.168.1.7 password secret
 neighbor 192.168.1.6 password secret
 neighbor 192.168.1.5 password secret
 neighbor 192.168.1.4 password secret
 neighbor 192.168.1.3 password secret
 neighbor 192.168.1.2 password secret
 neighbor 192.168.1.1 password secret
 !
 address-family ipv4
  discovery targeted-hello accept
  discovery transport-address 172.16.255.100
  !
  interface eth5
  !
  interface eth4
  !
  interface eth3
  !
  interface eth2
  !
 !
!
!
l2vpn TEST type vpls
 !
 member pseudowire mpw1
  neighbor lsr-id 192.168.1.1
  pw-id 100
 !
 member pseudowire mpw2
  neighbor lsr-id 192.168.1.2
  pw-id 100
 !
 member pseudowire mpw3
  neighbor lsr-id 192.168.1.3
  pw-id 100
 !
 member pseudowire mpw4
  neighbor lsr-id 192.168.1.4
  pw-id 100
 !
 member pseudowire mpw5
  neighbor lsr-id 192.168.1.5
  pw-id 100
 !
 member pseudowire mpw6
  neighbor lsr-id 192.168.1.6
  pw-id 100
 !
 member pseudowire mpw7
  neighbor lsr-id 192.168.1.7
  pw-id 100
 !
 member pseudowire mpw8
  neighbor lsr-id 192.168.1.8
  pw-id 100
 !
 member pseudowire mpw9
  neighbor lsr-id 192.168.1.9
  pw-id 100
 !
 member pseudowire mpw10
  neighbor lsr-id 192.168.1.10
  pw-id 100
 !
 member pseudowire mpw11
  neighbor lsr-id 192.168.1.11
  pw-id 100
 !
 member pseudowire mpw12
  neighbor lsr-id 192.168.1.12
  pw-id 100
 !
 member pseudowire mpw13
  neighbor lsr-id 192.168.1.13
  pw-id 100
 !
 member pseudowire mpw14
  neighbor lsr-id 192.168.1.14
  pw-id 100
 !
 member pseudowire mpw15
  neighbor lsr-id 192.168.1.15
  pw-id 100
 !
 member pseudowire mpw16
  neighbor lsr-id 192.168.1.16
  pw-id 100
 !
 member pseudowire mpw17
  neighbor lsr-id 192.168.1.17
  pw-id 100
 !
 member pseudowire mpw18
  neighbor lsr-id 192.168.1.18
  pw-id 100
 !
 member pseudowire mpw19
  neighbor lsr-id 192.168.1.19
  pw-id 100
 !
 member pseudowire mpw20
  neighbor lsr-id 192.168.1.20
  pw-id 100
 !
!
```

## Verification - Control Plane
![](https://s31.postimg.org/rdmgve3aj/s17.png)

## Verification - Data Plane