# Introduction 

This documents what it takes to run a full mirror, in terms of ACLs.


# MACROS

| Name | Description |
|------|-------------|
| $MY | IP address(es) of the mirror site(s) |
| $JFESLER | 216.218.228.112/28 ; 2001:470:1:18::/64 ; 2001:470:1f05:479::/64 |

`$JFESLER` acls are only needed, if jfesler is being given operational control. This will permit publishing code updates as part of standard test-ipv6.com deployments.


# INBOUND



## SERVER APPS

| Rule | Description |
|------|-------------|
| `permit tcp4 from any to $MY 80` | HTTP serving |
| `permit tcp6 from any to $MY 80` | HTTP serving |
| `permit tcp4 from $JFESLER to $MY 22` | SSH administration |
| `permit tcp4 from $JFESLER to $MY 22` | SSH administration |
| `permit udp6 from any to $MY 53` | DNS serving |


## CLIENT APPS

| Rule | Description |
|------|-------------|
| `permit tcp4 from any to any tcp-established` | wget, rsync, etc clients |
| `permit tcp6 from any to any tcp-established` | wget, rsync, etc clients |
| `permit udp4 from $MY 53 to any 1023+` | DNS client ; can alternately point to existing DNS resolvers |
| `permit udp6 from $MY 53 to any 1023+` | DNS client ; can alternately point to existing DNS resolvers |

# OUTBOUND

## SERVER APPS


| Rule | Description |
|------|-------------|
| `permit tcp4 from $MY 80 to any` | HTTP |
| `permit tcp6 from $MY 80 to any` | HTTP |
| `permit tcp4 from $MY 22 to any` | SSH administration |
| `permit tcp6 from $MY 22 to any` | SSH administration |
| `permit udp6 from $MY 53 to any` | DNS auth for "v6ns" test |



## CLIENT APPS 

| Rule | Description |
|------|-------------|
| `permit tcp4 from $MY to any` | wget, rsync etc clients |
| `permit tcp6 from $MY to any` | wget, rsync etc clients |
| `permit udp4 from $MY 1023+ to any 53 ` | DNS client; can alternately point to existing dns resolvers |
| `permit udp6 from $MY 1023+ to any 53 ` | DNS client; can alternately point to existing dns resolvers |


## 6TO4 GATEWAY

To implement a local RFC3068 gateway, one additional set of rules is needed.  

| Rule | Description |
|------|-------------|
| `permit protocol 41 from 192.88.99.1/32 to any` | RFC3068 return-relay, private |

Note we do not want to advertise this in any routing table; this is for the
local host only.  Also note - your edge firewall probably does egress
filtering to prevent spoofing.  This would need an alteration to permit
`192.88.99.1/32`.
