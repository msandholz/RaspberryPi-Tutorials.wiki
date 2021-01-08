# Raspberry PI Zero W

## Prepare Raspberry Pi
1. Download "RASPBIAN STRETCH WITH DESKTOP", unzip File and push it to sd-card.
2. On root directory on sd-card create empty "ssh"-file
3. On root directory on sd-card create a file named "wpa_supplicant.conf" and put following in:
      ```
      # Datei wpa_supplicant.conf in der Boot-Partition (Raspbian Jessie)
      network={
            ssid="wlan-bezeichnung"
            psk="passwort"
            key_mgmt=WPA-PSK
      }
      ```

      ```
      #Datei wpa_supplicant.conf in der Boot-Partition (Raspbian Stretch)
      country=DE  #omit if US
      ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
      update_config=1
      network={
            ssid="wlan-bezeichnung"
            psk="passwort"
            key_mgmt=WPA-PSK
      }
      ```
      
      ```
      #Datei wpa_supplicant.conf in der Boot-Partition (Raspbian Buster)
      ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
      update_config=1
      country=DE

      network={
	      ssid="WiFi SSID"
	      psk="WPA/WPA2 passphrase"
	      key_mgmt=WPA-PSK
      }
      ```
      
      
4. Insert sd-card into Raspberry Pi and boot it up.
5. Configure Raspberry Pi with ```sudo raspi-config```

      ```
      4 Localisation Options -> I1 Change Locale -> de_DE.UTF-8
      4 Localisation Options -> I2 Change Timezone -> Europe -> Berlin
      7 Advanced Options -> A1 Expand Filesystem
      8 Update
      ```

6. Update system with ```sudo apt-get update```