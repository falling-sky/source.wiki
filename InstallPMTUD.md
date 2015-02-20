# mtu1280d
## Forcing clients to validate connections through "tunneled" connections and verifying PMTUD works


```
 ____       _        _ 
| __ )  ___| |_ __ _| |
|  _ \ / _ \ __/ _` | |
| |_) |  __/ || (_| |_|
|____/ \___|\__\__,_(_)
```
**These instructions are considered beta.  Please share improvements back for others!**  You can either send comments to jfesler@gigo.com; or if significant edits are suggested, open an account on github.com and let me know your ID.  I'll grant you write access to edit directly.  Thanks!







A new feature (Feb 2015) of falling-sky is to do a more aggressive "large packet" test.  A new daemon (coupled with linux ip6tables rules) can create an artificial "Packet Too Big" message, to aggressive test any client who has anything larger than the minimum MTU size of 1280.

To do this test, we need additional work to a base install of falling-sky:

   * Additional IPv6 address allocated
   * Installed on your primary host
   * DNS name:  mtu1280.test-ipv6.example.com  (AAAA records only)
   * Firewalls, if any, permit port 80 to this new IP address
   * Host based firewall: ip6tables installed with custom NFQUEUE rule
   * New daemon listening (mtu1280d) to the NFQUEUE rule.

The benefit to all of this is not having to run an artificial IPv6 tunnel just to drop the MTU size; and not relying on the tunnel provider to send enough ICMPv6 "Packet Too Big" messages to clients.

## Host Configuration

 * Allocate IPv6 address for your VM's subnet
 * Configure the host to use this additional IPv6 address (This is OS specific)
 * Make sure the name is similar to your existing falling-sky hostnames, only starting with "mtu1280".  For example, "mtu1280.test-ipv6.example.com" for people running as a subdomain off of example.com.
 * Make sure this new address is ping6-able from another host.

### Additional IP address configurations

Red Hat:

Add to `/etc/sysconfig/network-scripts/ifcfg-eth0`:
```
IPV6ADDR_SECONDARIES=2001:db8:1:18::1280
```

Debian/Ubuntu:
Modify `/etc/network/interfaces` to add `pre-up` and `pre-down` your IPv6 aliases.
```
iface eth0 inet6 static
 address 2001:db8:1:18::119
 netmask 64
 gateway 2001:db8:1:18::1
 pre-up /sbin/ifconfig eth0 inet6 add 2001:db8:1:18::1280/64 
 pre-down /sbin/ifconfig eth0 inet6 del 2001:db8:1:18::1280/64
```



## Apache configuration

 * Some people have their apache configuration `Listen` to explicit IP addresses.  If this is the case for you, be sure to add the additional Listen statement.
 * You'll need to make sure that there is a new "Listen" statement that listens to your new IPv6 address.
 * You'll need to find your existing VirtualHost configuration; and add "ServerAlias 2001:db8:1:18::1280" (substitute your new IPv6 address)
 * Restart apache
 * Make sure that curl http://mtu1280.test-ipv6.example.com/ip/  works  .  If not, debug this before proceeding.


## mtu120d Installation

```
rsync -av fsky@rsync.test-ipv6.com:stable/mtu1280d .
cd mtu1280d
less README.md   # Check for prerequisites
make mtu1280d
sudo make install upstart
```

Depending on your platform, you may need to use `sudo make install init.d` instead.

At this point you'll need to start the daemon.  One of these should work:
 * `sudo service mtu1280d start` (upstart, ubuntu) 
 * `sudo start mtu1280d` (reported for Red Hat)
 * `sudo /etc/init.d/mtu1280d start" (init.d)

Make sure the daemon is listening.  Use "ps".   init.d users may see an additional "-d" flag in the command line.

```
guest% ps auxww |grep mtu1280d
root     28932  0.0  0.0  10560   136 ?        Ss   13:28   0:00 /usr/sbin/mtu1280d -q 1280
jfesler  28940  0.0  0.0  11744   884 pts/1    S+   13:28   0:00 grep mtu1280d
```

## Update ip6tables

This is something that is very site specific.  You'll need to identify how your OS  will persistently keep (and manage) iptables and ip6tables rules.

This is what jfesler does on ubuntu:

```bash
guest% cat /etc/rc.local 
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

iptables-restore /etc/iptables/rules.v4
ip6tables-restore /etc/iptables/rules.v6
exit 0
```

And then rules go in `/etc/iptables/rules.v4` and `/etc/iptables/rules.v6` .

RedHat: "On my RHEL6 system, persistent rules go in  /etc/sysconfig/ip6tables"


### Example iptables rules

You're going to need to add 2 rules.  The first rule goes in the mangle table; this is the rule that routes all large packets to mtu1280d to inspect and mark.  The second rule will actively drop the marked large packets.

```
ip6tables -t mangle -A PREROUTING -d 2001:db8:1:18::1280/128 -m length --length 1281:65535 -m comment --comment "Mark packets using mtu1280d as small enough (1280) or too big (1281)" -j NFQUEUE --queue-num 1280
ip6tables -A INPUT -m mark --mark 0x501 -m comment --comment "Drop packets marked 1281  (too big)" -j DROP
```

Adjust the IPv6 address to match what you assigned to your host.

This is a complete (but overly simple) example:

```
# Generated by ip6tables-save v1.4.21 on Wed Feb 18 10:14:54 2015
*mangle
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A PREROUTING -d 2001:470:1:18::1280/128 -m length --length 1281:65535 -m comment --comment "Mark packets using mtu1280d as small enough (1280) or too big (1281)" -j NFQUEUE --queue-num 1280
COMMIT
# Completed on Wed Feb 18 10:14:54 2015
# Generated by ip6tables-save v1.4.21 on Wed Feb 18 10:14:54 2015
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:CHECK_ABUSE - [0:0]
:ONLY-GIGO - [0:0]
-A INPUT -m mark --mark 0x501 -m comment --comment "Drop packets marked 1281  (too big)" -j DROP
COMMIT
# Completed on Wed Feb 18 10:14:54 2015
```




## Confirmation

Confirmation requires a separate IPv6 enabled host, that can run "curl" and "tcpdump".   Linux can work; I've also used my Mac.

### tcpdump

Run this on your client host.  Adjust the IPv6 address to match your new mtu1280 IPv6 address.

```
sudo tcpdump -i eth0 -vvv 'host 2001:db8:1:18::1280 or (ip6 and icmp6 and ip6[40] = 2)'
```
### curl

Run this on the same client host.  Adjust the hostname


```
curl
   'http://mtu1280.test-ipv6.example.com/ip/?size=1600&fill=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

You should see, the first time you run it, 
```
16:32:10.360612 IP6 (hlim 64, next-header TCP (6) payload length: 1415) <client>.57439 > <mtu1280>.http: Flags [P.], cksum 0x7c97 (incorrect -> 0x978b), seq 1:1384, ack 1, win 27, options [nop,nop,TS val 456950338 ecr 479507444], length 1383
...
16:32:10.369367 IP6 (hlim 252, next-header ICMPv6 (58) payload length: 1240) <mtu1280> > <client>: [icmp6 sum ok] ICMP6, packet too big, mtu 1280
```

The "packet too big" will be in response to the first TCP packet to that host where the payload length is more than 1280.

The second time you run the curl command, you'll see no packet too big - but you'll also see no packets larger than 1280 bytes.  This is due to your client host remembering the MTU.  The length of time this is remembered varies from OS to OS.

This should work:
```
ping6 -c 3 -s 1200  mtu1280.test-ipv6.example.com
```

This should either give Packet Too Big messages, or simply show as unresponsive:

```
ping6 -c 3 -s 1400  mtu1280.test-ipv6.example.com
```



## Update your Mirror Site Config!

In your /site/config.js of your web directory, find the "options" section, and add a new "v6mtu" option.  The value of this option is your new hostname.  Make sure that all options end in a comma; except the last option.

```
...
  "options": {
    ...
    "ip": "/ip/",
    "v6mtu": "mtu1280.test-ipv6.com"
  },
...
```

## Final Browser Test

 * Point your browser at your mirror site.
 * Shift-Reload the browser (to clear out any cached  /site/config.js)
 * Go to "Tests Run"
 * Go to "Technical Info"
 * Verify that "Test IPv6 large packet" shows "mtu1280.test-ipv6.domain.com" and success

## Final Request

Please let jfesler@test-ipv6.com know that you've installed this additional feature.  Jason will intentionally use a broken PMTUD host to verify that a large request fails.  It will also allow tracking of how many sites are now running the new feature.

The intent is that when enough mirrors install this, to (politely) compel remaining mirror operators to do the same, or be removed from the official mirrors list.  This is to provide a uniform test and scoring system for all sites globally.  (The fact that the master site has had this feature for 3 months, and mirrors NOT.. has been confusing to end users!)

