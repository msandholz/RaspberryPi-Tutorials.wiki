Diese Konfiguration behebt die Störungen die in der Konstellation MagentaTV-Receiver, Sunny-HomeManager und Raspberry PI auftreten:

Den gesamten Datenverkehr vom Sunny-HomeManager eingangsseitig droppen: `sudo iptables -I INPUT -s 192.168.178.25 -j DROP`

mDNS Multicast-Datenverkehr eingangsseitig droppen: `sudo iptables -I INPUT -s 224.0.0.1 -j DROP`

Multicast-Datenverkehr ausgangsseitig droppen:
```
sudo iptables -I OUTPUT -d 224.0.0.1 -j DROP
sudo iptables -I OUTPUT -d 224.0.0.22 -j DROP
sudo iptables -I OUTPUT -d 224.0.0.251 -j DROP
sudo iptables -I OUTPUT -d 239.255.255.250 -j DROP
```

Datenverkehr mit TCPDump püfen: `sudo tcpdump -i wlan0 -n igmp`