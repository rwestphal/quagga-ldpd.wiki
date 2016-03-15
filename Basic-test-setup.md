## Install

TODO

## Topology

TODO

![](http://www.inf.ufrgs.br/~rwestphal/files/ldpd-basic-test-setup.png)

## Configuration

#### Linux
XXX
<pre>
sysctl -w net.ipv4.ip_forward=1 
sysctl -w net.ipv4.conf.all.rp_filter=0
sysctl -w net.ipv6.conf.all.forwarding=1
ip link add name lo1 type dummy
ip link set dev lo1 up
ip addr add 4.4.4.4/32 dev lo1
ip -6 addr add 4:4:4::4/128 dev lo1
ip link set dev eth1 up
ip addr add 10.0.4.4/24 dev eth1
ip -6 addr add 2001:db8:4::4/64 dev eth1
ip link set dev eth2 up
ip addr add 10.0.3.4/24 dev eth2
ip -6 addr add 2001:db8:3::4/64 dev eth2
ip link add name mpw0 type dummy
ip link set dev mpw0 up
ip link add name mpw1 type dummy
ip link set dev mpw1 up
# static routes
ip -6 route add 2:2:2::2/128 via 2001:db8:3::2
ip -6 route add 3:3:3::3/128 via 2001:db8:4::3
</pre>

Edit /etc/quagga/ospfd.conf:
<pre>
router ospf
 network 4.4.4.4/32 area 0.0.0.0
 network 10.0.3.4/24 area 0.0.0.0
 network 10.0.4.4/24 area 0.0.0.0
!
</pre>

Edit /etc/quagga/ldpd.conf:
<pre>
mpls ldp
 dual-stack cisco-interop
 neighbor 3.3.3.3 password opensourcerouting
 neighbor 2.2.2.2 password opensourcerouting
 !
 address-family ipv4
  discovery transport-address 4.4.4.4
  label local advertise explicit-null
  !
  interface eth2
  !
  interface eth1
  !
 !
 address-family ipv6
  discovery transport-address 4:4:4::4
  !
  interface eth2
  !
  interface eth1
  !
 !
!
l2vpn ENG type vpls
 bridge br0
 member interface eth0
 !
 member pseudowire mpw1
  neighbor lsr-id 3.3.3.3
  pw-id 100
 !
 !
 member pseudowire mpw0
  neighbor lsr-id 1.1.1.1
  pw-id 100
 !
!
</pre>
#### OpenBSD
XXX
<pre>
sysctl net.inet.ip.forwarding=1
sysctl net.inet6.ip6.forwarding=1
ifconfig lo1 alias 3.3.3.3 netmask 255.255.255.255
ifconfig lo1 inet6 3:3:3::3/128
ifconfig em2 10.0.2.3/24 mpls
ifconfig em2 inet6 2001:db8:2::3/64
ifconfig em3 10.0.4.3/24 mpls
ifconfig em3 inet6 2001:db8:4::3/64
ifconfig em1 up
ifconfig bridge0 create
ifconfig bridge0 up
ifconfig mpw0 create
ifconfig mpw0 up
ifconfig mpw1 create
ifconfig mpw1 up
ifconfig bridge0 add em1
ifconfig bridge0 add mpw0
# static ipv6 routes 
route -n add 4:4:4::4/128 2001:db8:4::4
route -n add 2:2:2::2/128 2001:db8:2::2
</pre>

Edit /etc/quagga/ospfd.conf:
<pre>
router ospf
 network 10.0.2.3/24 area 0
 network 10.0.4.3/24 area 0
 network 3.3.3.3/32 area 0
!
</pre>

Edit /etc/quagga/ldpd.conf:
<pre>
mpls ldp
 dual-stack cisco-interop
 neighbor 2.2.2.2 password opensourcerouting
 neighbor 4.4.4.4 password opensourcerouting
 !
 address-family ipv4
  discovery transport-address 3.3.3.3
  !
  interface em3
  !
  interface em2
  !
 !
 address-family ipv6
  discovery transport-address 3:3:3::3
  !
  interface em3
  !
  interface em2
  !
 !
!
l2vpn ENG type vpls
 bridge br0
 member interface eth0
 !
 member pseudowire mpw0
  neighbor lsr-id 1.1.1.1
  pw-id 100
 !
 !
 member pseudowire mpw1
  neighbor lsr-id 4.4.4.4
  pw-id 100
 !
!
</pre>

#### Cisco routers
CE1 (IOS):
<pre>
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 !
!
</pre>

CE2 (IOS):
<pre>
interface FastEthernet0/0
 ip address 172.16.1.2 255.255.255.0
 !
!
</pre>

CE3 (IOS):
<pre>
interface FastEthernet0/0
 ip address 172.16.1.3 255.255.255.0
 !
!
</pre>

IOS-XE (1):
<pre>
l2vpn vfi context VFI 
 vpn id 1
 member pseudowire2
 member pseudowire1
!
bridge-domain 1 
 member GigabitEthernet1 service-instance 1
 member vfi VFI
!
interface Loopback1
 ip address 1.1.1.1 255.255.255.255
!
interface pseudowire1
 encapsulation mpls
 neighbor 3.3.3.3 100
!
interface pseudowire2
 encapsulation mpls
 neighbor 4.4.4.4 100
!
interface GigabitEthernet3
 ip address 10.0.1.1 255.255.255.0
 mpls ip
!
router ospf 1
 network 0.0.0.0 255.255.255.255 area 0
!
</pre>

IOS-XR (2):
<pre>
interface Loopback1
 ipv4 address 2.2.2.2 255.255.255.255
 ipv6 address 2:2:2::2/128
!
interface GigabitEthernet0/0/0/0
 ipv4 address 10.0.1.2 255.255.255.0
!
interface GigabitEthernet0/0/0/1
 ipv4 address 10.0.2.2 255.255.255.0
 ipv6 address 2001:db8:2::2/64
 ipv6 enable
!
interface GigabitEthernet0/0/0/2
 ipv4 address 10.0.3.2 255.255.255.0
 ipv6 address 2001:db8:3::2/64
 ipv6 enable
!
router static
 address-family ipv6 unicast
  3:3:3::3/128 2001:db8:2::3
  4:4:4::4/128 2001:db8:3::4
 !
!
router ospf 1
 router-id 2.2.2.2
 address-family ipv4 unicast
 area 0
  interface Loopback1
  !
  interface GigabitEthernet0/0/0/0
  !
  interface GigabitEthernet0/0/0/1
  !
  interface GigabitEthernet0/0/0/2
  !
 !
!
mpls ldp
 router-id 2.2.2.2
 neighbor
  3.3.3.3:0 password clear opensourcerouting
  4.4.4.4:0 password clear opensourcerouting
 !
 address-family ipv4
 !
 address-family ipv6
  discovery transport-address 2:2:2::2
 !
 interface GigabitEthernet0/0/0/0
  address-family ipv4
  !
 !
 interface GigabitEthernet0/0/0/1
  address-family ipv4
  !
  address-family ipv6
  !
 !
 interface GigabitEthernet0/0/0/2
  address-family ipv4
  !
  address-family ipv6
  !
 !
!
</pre>

## Verification - Control Plane
TODO

## Verification - Data Plane
TODO