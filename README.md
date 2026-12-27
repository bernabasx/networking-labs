# Lab 1: Three subnets with DHCP

## Goal
Divide 192.168.50.0/24 for Students, Office and Admin, and give PCs addresses with DHCP.

## IP plan
| Group | Network | Gateway |
|---|---|---|
| Students | 192.168.50.0/25 | 192.168.50.1 |
| Office | 192.168.50.128/26 | 192.168.50.129 |
| Admin | 192.168.50.192/28 | 192.168.50.193 |

## Main commands
```
interface g0/0
 ip address 192.168.50.1 255.255.255.128
 no shutdown
interface g0/1
 ip address 192.168.50.129 255.255.255.192
 no shutdown
interface g0/2
 ip address 192.168.50.193 255.255.255.240
 no shutdown

ip dhcp excluded-address 192.168.50.1
ip dhcp excluded-address 192.168.50.129
ip dhcp excluded-address 192.168.50.193

ip dhcp pool STUDENTS
 network 192.168.50.0 255.255.255.128
 default-router 192.168.50.1
ip dhcp pool OFFICE
 network 192.168.50.128 255.255.255.192
 default-router 192.168.50.129
ip dhcp pool ADMIN
 network 192.168.50.192 255.255.255.240
 default-router 192.168.50.193
```

## Problem I had and how I fixed it
I typed a subnet mask after "ip dhcp excluded-address". This command expects a start and end address, so it excluded the Admin addresses. I removed it with "no" and entered only the gateway address.

## Result
Pings to the Office and Admin PCs succeeded.

![Topology](topology.png)
![Ping results](ping-results.png)
