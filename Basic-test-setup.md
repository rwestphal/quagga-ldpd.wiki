## Install

TODO

## Topology

TODO

![](http://www.inf.ufrgs.br/~rwestphal/files/ldpd-basic-test-setup.png)

## Configuration

#### Linux

#### OpenBSD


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
  3.3.3.3:0 password encrypted 07003149401A161005110E1E0B3F3F2D2634
  4.4.4.4:0 password encrypted 04541B030132435B1B1A00051D1E180D242C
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