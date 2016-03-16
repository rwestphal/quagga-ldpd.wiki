## Introduction

This project is a full featured port of the OpenBSD ldpd(8) daemon to the Quagga routing suite.

As of now, only the LDP signaling is implemented in Quagga. In other words, the exchanged label mappings are not installed in the LFIB (kernel). Work is being done to implement basic MPLS functionality in zebra to overcome this limitation.

## Supported standards

* L. Andersson, I. Minei, and B. Thomas, LDP Specification, RFC 5036, October 2007.
* R. Asati, C. Pignataro, K. Raza, V. Manral, and R. Papneja, Updates to LDP for IPv6, RFC 7552, June 2015.
* L. Martini, E. Rosen, N. El-Aawar, T. Smith, and G. Heron, Pseudowire Setup and Maintenance Using the Label Distribution Protocol (LDP), RFC 4447, April 2006.
* M. Lasserre and V. Kompella, Virtual Private LAN Service (VPLS) Using Label Distribution Protocol (LDP) Signaling, RFC 4762, January 2007.
* S. Bryant, G. Swallow, L. Martini, and D. McPherson, Pseudowire Emulation Edge-to-Edge (PWE3) Control Word for Use over an MPLS PSN, RFC 4385, February 2006.


## Install

To install quagga-ldpd, take the following steps (applicable to all supported OSes):
<pre>
$ git clone https://github.com/rwestphal/quagga-ldpd.git
$ cd quagga-ldpd
$ autoreconf -i
$ ./configure --enable-ldpd --sysconfdir=/etc/quagga --localstatedir=/var/run
$ make
# make install
</pre>

For OpenBSD, you might need to specify the AUTOCONF_VERSION and the AUTOMAKE_VERSION environment variables before anything else:
<pre>
$ export AUTOCONF_VERSION="2.69"
$ export AUTOMAKE_VERSION="1.15"
</pre>

## Topology

In this topology there are 3 PE routers, 3 CE routers and one P router (not attached no any consumer site).

All routers have IPv4 addresses and OSPF is used as the IGP. The three routers from the bottom of the picture, P, PE2 and PE3, are also configured for IPv6 (dual-stack) and static IPv6 routes are used to provide connectivity among them.

The three CEs share the same VPLS membership. LDP is used to set up the LSPs among the PEs and to signal the pseudowires. MD5 authentication is used to protect all LDP sessions.


![](http://www.inf.ufrgs.br/~rwestphal/files/ldpd-basic-test-setup.png)

## Configuration

#### Linux
1 - Enable IPv4/v6 forwarding:
<pre>
# sysctl -w net.ipv4.ip_forward=1 
# sysctl -w net.ipv6.conf.all.forwarding=1
</pre>

2 - Set up the interfaces:
<pre>
# ip link add name lo1 type dummy
# ip link set dev lo1 up
# ip addr add 4.4.4.4/32 dev lo1
# ip -6 addr add 4:4:4::4/128 dev lo1
# ip link set dev eth1 up
# ip addr add 10.0.4.4/24 dev eth1
# ip -6 addr add 2001:db8:4::4/64 dev eth1
# ip link set dev eth2 up
# ip addr add 10.0.3.4/24 dev eth2
# ip -6 addr add 2001:db8:3::4/64 dev eth2
</pre>

3 - Set up the bridge and pseudowire interfaces:
<pre>
# ip link add type bridge
# ip link set dev bridge0 up
# ip link set dev eth0 master bridge0
# ip link add name mpw0 type dummy
# ip link set dev mpw0 up
# ip link set dev mpw0 master bridge0
# ip link add name mpw1 type dummy
# ip link set dev mpw1 up
# ip link set dev mpw1 master bridge0
</pre>

> Note: MPLS support in the Linux kernel is very recent and it still doesn't support pseudowire interfaces. We are using here dummy interfaces just to show how the VPLS configuration should looks like in the future.

4 - Add static IPv6 routes for the remote loppbacks:
<pre>
# ip -6 route add 2:2:2::2/128 via 2001:db8:3::2
# ip -6 route add 3:3:3::3/128 via 2001:db8:4::3
</pre>

5 - Edit /etc/quagga/ospfd.conf:
<pre>
router ospf
 network 4.4.4.4/32 area 0.0.0.0
 network 10.0.3.4/24 area 0.0.0.0
 network 10.0.4.4/24 area 0.0.0.0
!
</pre>

6 - Edit /etc/quagga/ldpd.conf:
<pre>
mpls ldp
 dual-stack cisco-interop
 neighbor 3.3.3.3 password opensourcerouting
 neighbor 2.2.2.2 password opensourcerouting
 !
 address-family ipv4
  discovery transport-address 4.4.4.4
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
 member pseudowire mpw0
  neighbor lsr-id 1.1.1.1
  pw-id 100
 !
 member pseudowire mpw1
  neighbor lsr-id 3.3.3.3
  neighbor address 3:3:3::3
  pw-id 100
 !
!
</pre>
#### OpenBSD
1 - Enable IPv4/v6 forwarding:
<pre>
# sysctl net.inet.ip.forwarding=1
# sysctl net.inet6.ip6.forwarding=1
</pre>

2 - Set up the interfaces:
<pre>
# ifconfig lo1 alias 3.3.3.3 netmask 255.255.255.255
# ifconfig lo1 inet6 3:3:3::3/128
# ifconfig em2 10.0.2.3/24 mpls
# ifconfig em2 inet6 2001:db8:2::3/64
# ifconfig em3 10.0.4.3/24 mpls
# ifconfig em3 inet6 2001:db8:4::3/64
# ifconfig em1 up
</pre>

3 - Set up the bridge and pseudowire interfaces:
<pre>
# ifconfig bridge0 create
# ifconfig bridge0 up
# ifconfig mpw0 create
# ifconfig mpw0 up
# ifconfig mpw1 create
# ifconfig mpw1 up
# ifconfig bridge0 add em1
# ifconfig bridge0 add mpw0
</pre>

4 - Add static IPv6 routes for the remote loppbacks:
<pre>
# route -n add 4:4:4::4/128 2001:db8:4::4
# route -n add 2:2:2::2/128 2001:db8:2::2
</pre>

5 - Edit /etc/quagga/ospfd.conf:
<pre>
router ospf
 network 10.0.2.3/24 area 0
 network 10.0.4.3/24 area 0
 network 3.3.3.3/32 area 0
!
</pre>

6 - Edit /etc/quagga/ldpd.conf:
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
 member pseudowire mpw1
  neighbor lsr-id 4.4.4.4
  neighbor address 4:4:4::4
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
Verify that all the required adjacencies and neighborships sessions were established:

**Linux**
<pre>
linux# show mpls ldp afi-all discovery 
AF   ID              Type     Source           Holdtime
ipv4 1.1.1.1         Targeted 1.1.1.1                45
ipv6 2.2.2.2         Link     eth2                   15
ipv6 3.3.3.3         Link     eth1                   15
#
linux# show mpls ldp afi-all neighbor 
AF   ID              State       Remote Address    Uptime
ipv4 1.1.1.1         OPERATIONAL 1.1.1.1         00:01:25
ipv6 2.2.2.2         OPERATIONAL 2:2:2::2        04:24:41
ipv6 3.3.3.3         OPERATIONAL 3:3:3::3        04:25:42
</pre>

**OpenBSD**
<pre>
openbsd# show mpls ldp afi-all discovery
AF   ID              Type     Source           Holdtime
ipv4 1.1.1.1         Targeted 1.1.1.1                45
ipv6 2.2.2.2         Link     em2                    15
ipv6 4.4.4.4         Link     em3                    15
#
openbsd# show mpls ldp afi-all neighbor
AF   ID              State       Remote Address    Uptime
ipv4 1.1.1.1         OPERATIONAL 1.1.1.1         04:46:52
ipv6 2.2.2.2         OPERATIONAL 2:2:2::2        04:20:17
ipv6 4.4.4.4         OPERATIONAL 4:4:4::4        04:20:33
</pre>

**IOS-XR**
<pre>
RP/0/0/CPU0:ios#show mpls ldp afi-all discovery 
Tue Mar 15 18:35:07.779 UTC

Local LDP Identifier: 2.2.2.2:0
Discovery Sources:
  Interfaces:
    GigabitEthernet0/0/0/0 : xmit/recv
      VRF: 'default' (0x60000000)
      LDP Id: 1.1.1.1:0, Transport address: 1.1.1.1
          Hold time: 15 sec (local:15 sec, peer:15 sec)

    GigabitEthernet0/0/0/1 : xmit/recv
      VRF: 'default' (0x60000000)
      LDP Id: 3.3.3.3:0, Transport address: 3.3.3.3
          Hold time: 15 sec (local:15 sec, peer:15 sec)

      LDP Id: 3.3.3.3:0, Transport address: 3:3:3::3
          Hold time: 15 sec (local:15 sec, peer:15 sec)

    GigabitEthernet0/0/0/2 : xmit/recv
      VRF: 'default' (0x60000000)
      LDP Id: 4.4.4.4:0, Transport address: 4.4.4.4
          Hold time: 15 sec (local:15 sec, peer:15 sec)

      LDP Id: 4.4.4.4:0, Transport address: 4:4:4::4
          Hold time: 15 sec (local:15 sec, peer:15 sec)
RP/0/0/CPU0:ios#
RP/0/0/CPU0:ios#show mpls ldp neighbor 
Tue Mar 15 18:33:24.026 UTC

Peer LDP Identifier: 1.1.1.1:0
  TCP connection: 1.1.1.1:646 - 2.2.2.2:55520
  Graceful Restart: No
  Session Holdtime: 180 sec
  State: Oper; Msgs sent/rcvd: 435/421; Downstream-Unsolicited
  Up time: 05:56:19
  LDP Discovery Sources:
    IPv4: (1)
      GigabitEthernet0/0/0/0
    IPv6: (0)
  Addresses bound to this peer:
    IPv4: (2)
      1.1.1.1        10.0.1.1       
    IPv6: (0)

Peer LDP Identifier: 3.3.3.3:0
  TCP connection: 3:3:3::3:9107 - 2:2:2::2:646; MD5 on
  Graceful Restart: No
  Session Holdtime: 180 sec
  State: Oper; Msgs sent/rcvd: 317/288; Downstream-Unsolicited
  Up time: 04:26:03
  LDP Discovery Sources:
    IPv4: (1)
      GigabitEthernet0/0/0/1
    IPv6: (1)
      GigabitEthernet0/0/0/1
  Addresses bound to this peer:
    IPv4: (4)
      3.3.3.3        10.0.2.3       10.0.4.3       192.168.1.101  
    IPv6: (6)
      3:3:3::3       2001:db8:2::3  2001:db8:4::3  fe80::1        
      fe80::a00:27ff:fe05:860b      fe80::a00:27ff:fed4:5238      

Peer LDP Identifier: 4.4.4.4:0
  TCP connection: 4:4:4::4:38630 - 2:2:2::2:646; MD5 on
  Graceful Restart: No
  Session Holdtime: 180 sec
  State: Oper; Msgs sent/rcvd: 322/289; Downstream-Unsolicited
  Up time: 04:25:18
  LDP Discovery Sources:
    IPv4: (1)
      GigabitEthernet0/0/0/2
    IPv6: (1)
      GigabitEthernet0/0/0/2
  Addresses bound to this peer:
    IPv4: (4)
      4.4.4.4        10.0.3.4       10.0.4.4       192.168.1.104  
    IPv6: (10)
      4:4:4::4       2001:db8:3::4  
      2001:db8:3:0:a00:27ff:fec7:7bf0              2001:db8:4::4  
      fe80::a00:27ff:feb4:d39d      fe80::a00:27ff:fec7:b94       
      fe80::a00:27ff:fec7:7bf0      fe80::5048:bbff:fe90:790      
      fe80::c802:86ff:fe97:7045     fe80::f873:b6ff:fe74:5356
</pre>

Now, on the Linux box, verify that there's a remote label for each PE address:

**Linux**
<pre>
linux# show mpls ldp afi-all binding
1.1.1.1/32
        Local binding: label: 20
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             imp-null
            2.2.2.2             24000
            3.3.3.3             20
2.2.2.2/32
        Local binding: label: 21
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             18
            2.2.2.2             imp-null
            3.3.3.3             21
3.3.3.3/32
        Local binding: label: 22
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             21
            2.2.2.2             24003
            3.3.3.3             imp-null
4.4.4.4/32
        Local binding: label: imp-null
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             22
            2.2.2.2             24001
            3.3.3.3             22
10.0.1.0/24
        Local binding: label: 23
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             imp-null
            2.2.2.2             imp-null
            3.3.3.3             23
10.0.2.0/24
        Local binding: label: 24
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             20
            2.2.2.2             imp-null
            3.3.3.3             imp-null
10.0.3.0/24
        Local binding: label: imp-null
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             19
            2.2.2.2             imp-null
            3.3.3.3             24
10.0.4.0/24
        Local binding: label: imp-null
        Remote bindings:
            Peer                Label
            -----------------   ---------
            1.1.1.1             23
            2.2.2.2             24002
            3.3.3.3             imp-null
2:2:2::2/128
        Local binding: label: 18
        Remote bindings:
            Peer                Label
            -----------------   ---------
            2.2.2.2             imp-null
            3.3.3.3             18
3:3:3::3/128
        Local binding: label: 19
        Remote bindings:
            Peer                Label
            -----------------   ---------
            2.2.2.2             24007
4:4:4::4/128
        Local binding: label: imp-null
        Remote bindings:
            Peer                Label
            -----------------   ---------
            2.2.2.2             24006
            3.3.3.3             19
2001:db8:2::/64
        Local binding: label: -
        Remote bindings:
            Peer                Label
            -----------------   ---------
            2.2.2.2             imp-null
            3.3.3.3             imp-null
2001:db8:3::/64
        Local binding: label: imp-null
        Remote bindings:
            Peer                Label
            -----------------   ---------
            2.2.2.2             imp-null
2001:db8:4::/64
        Local binding: label: imp-null
        Remote bindings:
            Peer                Label
            -----------------   ---------
            3.3.3.3             imp-null
</pre>

Check if the pseudowires are up:
<pre>
linux# show l2vpn atom vc 
Interface Peer ID         VC ID      Name             Status    
--------- --------------- ---------- ---------------- ----------
mpw1      3.3.3.3         100        a                UP        
mpw0      1.1.1.1         100        a                UP
</pre>

Check the label bindings of the pseudowires:
<pre>
linux# show l2vpn atom binding 
  Destination Address: 1.1.1.1, VC ID: 100
    Local Label:  17
        Cbit: 1,    VC Type: Ethernet,    GroupID: 0
        MTU: 1500
    Remote Label:  16
        Cbit: 1,    VC Type: Ethernet,    GroupID: 0
        MTU: 1500
  Destination Address: 3.3.3.3, VC ID: 100
    Local Label:  16
        Cbit: 1,    VC Type: Ethernet,    GroupID: 0
        MTU: 1500
    Remote Label:  17
        Cbit: 1,    VC Type: Ethernet,    GroupID: 0
        MTU: 1500
</pre>

## Verification - Data Plane
TODO