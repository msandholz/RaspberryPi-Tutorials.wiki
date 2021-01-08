### Step 1: Uncomment the WLAN driver 

* Open file with `sudo nano /etc/modprobe.d/blacklist-rtl8192cu.conf`
* Add the following lines:
  ```
  blacklist brcmfmac
  blacklist brcmutil
  ```

### Reboot Raspberry Pi with `sudo reboot`