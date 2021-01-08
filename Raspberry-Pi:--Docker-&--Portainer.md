# Install Docker
1. Login with SSH
2. Install Docker with `pi@octopi:~ $ curl -sSL https://get.docker.com | sh`
3. Enable Docker as service: `pi@octopi:~ $ sudo systemctl enable docker`
4. Start Docker: `pi@octopi:~ $ sudo systemctl start docker`
4. Request Docker status: `pi@octopi:~ $ sudo systemctl status docker`
   ```
   ● docker.service - Docker Application Container Engine
       Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
       Active: active (running) since Fri 2021-01-08 16:22:22 GMT; 3min 18s ago
          Docs: https://docs.docker.com
      Main PID: 17944 (dockerd)
          Tasks: 13
         CGroup: /system.slice/docker.service
                 └─17944 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
   ```