### Step 1: Open file for autostart: `sudo nano /etc/rc.local`

### Step 2: Find `exit 0` in file

### Step 3: Insert the following command below`exit 0` 

```
   xinit /usr/bin/chromium-browser --no-sandbox --no-first-run --window-size=1920,1080 --noerrordialogs --start-fullscreen \
     --start-maximize --disable-notifications --disable-infobars --kiosk --incognito Username:Password@http://Beispieldomäne.de:8080 &
```

