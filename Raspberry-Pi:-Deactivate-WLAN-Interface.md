### Step 1: uncomment WLAN driver with `sudo nano /etc/modprobe.d/blacklist-rtl8192cu.conf`

Add the following lines:
```
blacklist brcmfmac
blacklist brcmutil
```

### Reboot Raspberry Pi with `sudo reboot`