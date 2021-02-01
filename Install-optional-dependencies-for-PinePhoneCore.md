PinePhoneCore keeps a list of available CLI tools on the host PinePhone. 

We're currently testing for those. Make sure they're all available if possible, but there's a ranking/failover system for most features in case one isnt available. Eg. to set the local IP, we try IFCONFIG first, if that's not available, we use IP - I've sorted their execution order based on speed in the code.

```
ifconfig
ip
iw
iwconfig
iwlist
iwgetid
nmcli
rfkill
```