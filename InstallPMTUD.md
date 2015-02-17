# mtu1280d - Forcing clients to validate connections through "tunneled" connections and verifying PMTUD works

A new feature (Feb 2015) of falling-sky is to do a more aggressive "large packet" test.  A new daemon (coupled with linux ip6tables rules) can create an artificial "Packet Too Big" message, to aggressive test any client who has anything larger than the standard MTU size of 1280.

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

## Apache configuration

 * You'll need to make sure that there is a new "Listen" statement that listens to your new IPv6 address.
 * You'll need to find your existing VirtualHost configuration; and add "ServerAlias 2001:db1::1" (substitute your new IPv6 address)
 * Restart apache
 * Make sure that curl http://mtu1280.test-ipv6.example.com/ip/  works  .  If not, debug this before proceeding.


## mtu120d Installation

```
rsync -av fsky@rsync.test-ipv6.com:stable/mtu1280d .
cd mtu1280d
make mtu1280d
sudo make install upstart
```

Depending on your platform, you may need to use `sudo make install init.d` instead.

At this point you'll need to start the daemon.

`sudo service mtu1280d start` (upstart) or `sudo /etc/init.d/mtu1280d start" (init.d)

Make sure the daemon is listening.  Use "ps".

```
guest% ps auxww |grep mtu1280d
root     28932  0.0  0.0  10560   136 ?        Ss   13:28   0:00 /usr/sbin/mtu1280d -d -q 1280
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

### Example rule

```
-A INPUT -d **2001:470:1f04:d63::2/128** -m length --length 1281:65535 -j NFQUEUE --queue-num 1280
```
