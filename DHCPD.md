See [[Configuration-Management-and-Service-Discovery]]

DHCP is handled by [ISC](http://www.isc.org) dhcpd.  On selected Hypervisors, config management maintains and initial shell config - `/etc/dhcpd/dhcpd.conf` - and sets up [confd](https://github.com/kelseyhightower/confd) to manage configurations for hypervisors - `/etc/dhcpd/hypervisors.conf` - and guests - `/etc/dhcpd/guests.conf`.  Confd is used here as changes need to be noticed quickly.

For Hypervisors, the configs set up the [necessary information](http://ipxe.org/cfg/user-class) for ipxe.  The "next-file" for the iPXE boot is set to the [[ipxe configuration service]] at the well known "ipxe.services.lochness.local" name.

DNS servers are set to the servers that have registered with the [[DNS Services]].