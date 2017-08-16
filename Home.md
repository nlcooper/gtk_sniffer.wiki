![Running in Ubuntu 17.04](https://s3-us-west-2.amazonaws.com/nlloyd.share/Screenshot+from+2017-08-16+01-29-21.png)  
  
WiFi Sniffer v1.0  
  
requirements: python 2.7, libgtk3 3.0 or higher, gksu (to execute)  
  
This program is a frontend for tcpdump, using ip and iw to handle the network interface. If you have more than one wireless adapter installed, it will currently automatically select the first interface found via 'iw dev'. One must use gksu in order to run the program; superuser permission is required to modify wireless adapters and run tcpdump. There is currently limited error handling--there will be a message printed to the console if there's an error, but the program doesn't correct the error, yet. The program is not yet 'idiotproof', either: it's possible to select invalid channel/width combinations and it's possible to close the window while the interface is capturing packets.  
  
The program uses the following methods to capture packets for interface phyX wlanX:  
  
  
nmcli d disconnect wlanX  
ip link set wlanX down  
iw wlanX del  
iw phy phyX interface add mon0 type monitor  
ip link set monX up  
iw monX set channel <channel> <width>  
tcpdump -i monX -w date_time.pcap -ttvvv -s 0  
ip link set monX down  
iw monX del  
iw phy phyX interface add wlanX type managed  
ip link set wlanX up