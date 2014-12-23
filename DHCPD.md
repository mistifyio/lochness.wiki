DHCP is handled by [ISC](http://www.isc.org) dhcpd.  Configs are generated using [confd](https://github.com/kelseyhightower/confd) and the information stored in etcd.  

Some thoughts:

We could run dhcpd on each host, but this may cause a "reply storm."  

We could run dhcp-relay on each host, but we'd also have the same issues with "reply storms."

We could "elect" a couple of servers in each subnet to run dhcpd. We'd have to have a mechanism to either automatically detect this, or we'd need to expose config options to set this. For lochness, in it's simplicity, we may want to be more explicit rather than trying to be "cute" and automate it. Could just use a metadata key "dhcpd" and if set to true, then setup dhcpd?


