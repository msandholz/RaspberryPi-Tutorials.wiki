## Install TCPDump
TCP Dump installieren: `sudo apt-get install tcpdump`

## Options of TCPDump
Man kann mit folgenden Optionen Filter setzen:
```
-n ... keine DNS Auflösung (kostet Zeit)
-i ... Interface (z. B. eth0 oder wlan0)
-s ... Aufgezeichnete Paket Info (96 reicht für die TCP/IP Header)
-C ... max. Größe des Files (in MByte)
-W ... Anzahl der erstellen Files
-w ... Dateiname
```

## Beispiele
Datenverkehr am Interface 'eth0' mitschneiden: `sudo tcpdump -i eth0` 

Limit the capture to 100 packets: `sudo tcpdump -c 100` 

IGMP Protokoll mitschneiden: `sudo tcpdump -i eth0 igmp`

TCP Port 80 und 9100 mitschneiden: `tcpdump -i eth0 'tcp port 80 or tcp port 9100'`