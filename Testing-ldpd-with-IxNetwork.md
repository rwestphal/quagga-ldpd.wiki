## Introduction

This page is a step-by-step guide for testing Quagga-ldpd using IxNetwork. The purpose of this test is to push ldpd to its limits and see how well it performs under pressure (hundreds of neighbors and thousands of label mappings).

## Set up the Topology

1 - Create a new IxNetwork test scenario and then click on the "New Topology" button:

![](https://s32.postimg.org/7f1gl9xpx/image.png)

2 - Click on "Add Chassis" and insert the IP address of your Ixia chassis:

![](https://s32.postimg.org/tfmefn5rp/image.png)

3 - Select one card (it must be connected to the DUT):

![](https://s32.postimg.org/i4jqr9ywl/image.png)

4 - Select at least two ports. In our case we'll use four ports:

![](https://s32.postimg.org/fbqj78yk5/image.png)

5 - Click on the "NextGen" tab, select the "Basic LDP" and "OSPFv2" options and then click on "Finish":

![](https://s31.postimg.org/dkshd34p7/image.png)

6 - This is what you will get:

![](https://s32.postimg.org/gtbzit3at/image.png)

7 - Hover over the green switch and click on "Add Device Group":

![](https://s32.postimg.org/agwu8z08l/image.png)

8 - Once again, select the "Basic LDP" and "OSPFv2" options and then click on "Finish". At this point, the test topology should look like this:

![](https://s32.postimg.org/5wanu1gj9/image.png)

9 - Hover over the "Device Group 1" and click on "Add Network Group":

![](https://s32.postimg.org/nnma8hvxx/image.png)

10 - Select "IPv4 Prefix Pools" and click on "Finish":

![](https://s32.postimg.org/ev5bktat1/s9_2.png)

11 - Do the same for "Device Group 2":

![](https://s32.postimg.org/7ulx5ryet/s11.png)

12 - Now, hover over "Network Group 1" and click on "Add Device Group":

![](https://s32.postimg.org/4c9x9dxit/s12.png)

13 - Select the "LDP PW/VPLS" option and click on "Finish":

![](https://s32.postimg.org/4qb98zhmd/s13.png)

14 - The end topology should look like this:

![](https://s32.postimg.org/3pb0jv0mt/s14.png)

15 - Now rename the device and network groups as indicated below. You can also change the Ixia multipliers to scale the topology according to your needs:

![](https://s32.postimg.org/s7347r379/s16.png)

## Configure the Ixia topology

Configure the Ixia Device and Network groups as follows:

### P Routers - 1

* Device tab: Router ID: Incremental (Start Value: 10.1.0.2, Step: 0.0.0.1, Port Step: 0.1.0.0)
* IPv4 tab: Address: Incremental (Start Value: 10.1.0.2, Step: 0.0.0.1, Port Step: 0.1.0.0)
* IPv4 tab: Prefix: Single value (Value: 16)
* IPv4 tab: Gateway: Incremental (Start Value: 10.1.0.1, Step: 0.0.0.0, Port Step: 0.1.0.0)

### PE Networks

* IPV4 Prefix Pools tab: Network Address: Incremental (Start Value: 192.168.1.1, Step: 0.0.0.1)
* IPV4 Prefix Pools tab: Prefix Length: Single value (Value: 32)

### PE Routers

* Device tab: Router ID: Incremental (Start Value: 192.168.1.1, Step: 0.0.0.1)
* IPv4 Loopback tab: Address: Incremental (Start Value: 192.168.1.1, Step: 0.0.0.1)
* IPv4 Loopback tab: Prefix: Single value (Value: 32)
* LDP PW/VPLS tab: VC ID: Single value (Value: 100)
* LDP PW/VPLS tab: Peer Address: Single value (Value: 172.16.255.100)
* LDP PW/VPLS tab: C-Bit Enabled: Yes
* LDP Targeted Peer tab: Authentication: MD5
* LDP Targeted Peer tab: MD5 Key: secret
* LDP Targeted Peer tab: DUT IP Address: 172.16.255.100

### P Routers - 2

* Device tab: Router ID: Incremental (Start Value: 10.1.1.0, Step: 0.0.0.1, Port Step: 0.1.0.0)
* IPv4 tab: Address: Incremental (Start Value: 10.1.1.0, Step: 0.0.0.1, Port Step: 0.1.0.0)
* IPv4 tab: Prefix: Single value (Value: 16)
* IPv4 tab: Gateway: Incremental (Start Value: 10.1.0.1, Step: 0.0.0.0, Port Step: 0.1.0.0)

### P Networks

* IPV4 Prefix Pools tab: Network Address: Incremental (Start Value: 201.1.0.0, Step: 0.0.0.4)
* IPV4 Prefix Pools tab: Prefix Length: Single value (Value: 30)

## Configure the DUT

1 - Enable IP/MPLS forwarding in the kernel:
```
# sysctl -w net.ipv4.ip_forward=1
# modprobe mpls-router
# modprobe mpls-iptunnel
# echo 100000 > /proc/sys/net/mpls/platform_labels
# echo 1 > /proc/sys/net/mpls/conf/eth2/input
# echo 1 > /proc/sys/net/mpls/conf/eth3/input
# echo 1 > /proc/sys/net/mpls/conf/eth4/input
# echo 1 > /proc/sys/net/mpls/conf/eth5/input
```

2 - Set up the interfaces:
```
# ifconfig eth2 10.1.0.1/16
# ifconfig eth3 10.2.0.1/16
# ifconfig eth4 10.3.0.1/16
# ifconfig eth5 10.4.0.1/16
# ip -4 addr add 172.16.255.100/32 dev lo
```

3 - Edit /etc/quagga/ospfd.conf:
```
router ospf
 network 10.1.0.0/16 area 0.0.0.0
 network 10.2.0.0/16 area 0.0.0.0
 network 10.3.0.0/16 area 0.0.0.0
 network 10.4.0.0/16 area 0.0.0.0
 network 172.16.255.100/32 area 0.0.0.0
```

4 - Edit /etc/quagga/ldpd.conf:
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

5 - Run zebra, ospfd and ldpd.

## Verification

Start all protocols from main ribbon. If everything was configured correctly, the device groups will turn to green indicating that all OSPF and LDP sessions were established successfully:

![](https://s31.postimg.org/rdmgve3aj/s17.png)

On the DUT, use the "show mpls ldp" commands to make sure that all the neighborships are up and that the LIB was populated accordingly. It's also possible to use the IxNetwork Traffic Generator to validate the DUT MPLS forwarding plane.

Now, in order to see how much load ldpd can handle, increase the Ixia multipliers until some sessions start to flap. Flapping sessions indicate that either the DUT or the Ixia chassis are running out of memory or processing power. If the DUT run out of resources first, then gradually decrease the Ixia multipliers until the test topology gets stable again. Now you'll have the limit of state that the DUT can handle using ospfd and ldpd. Example: 500 OSPF/LDP neighborships and 10k routes/label mappings. If the culprit of the flapping sessions is the Ixia chassis, then it needs to be upgraded. It's possible to monitor the memory consumption and CPU usage of the chassis' ports by looking at the "Port Statistics" tab in the IxNetwork "Statistics" window.