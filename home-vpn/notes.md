```
# Setup Guide: Headscale, Tailscale, and Samba NAS
- From C.

## 1. Installation
Install required packages:
```bash
# Install headscale, tailscale, and samba
sudo apt install headscale tailscale samba
```

2. *Setup Files*
*Samba*
1. Setup user:
```
bash
sudo smbpasswd -a [User]  # Add user
sudo smbpasswd -e [User]  # Enable user
```

2. Samba config (`/etc/samba/smb.conf`):
```
[global]
  interfaces = lo tailscale0
  bind interfaces only = yes
  hosts allow = 127.0.0.1 100.64.0.0/10
  socket options = TCP_NODELAY
  server min protocol = SMB3

[SharedFiles]
  path = /
  guest ok = no
  valid users = cyn  # Set user in step 2
  browseable = yes
  read only = no
```

*Headscale*
1. Headscale config (`/etc/headscale/config.yaml`):
```
server_url: http://[your local server IP]:8080
listen_addr: 0.0.0.0:8080
```

3. *Set up Headscale Nodes*
1. Create user:
```
bash
sudo headscale users create <USERNAME>
```

2. Create node:
```
bash
tailscale up --login-server https://<YOUR_HEADSCALE_URL>
# OR with preauth key:
tailscale up --login-server https://<YOUR_HEADSCALE_URL> --authkey <PREAUTH_KEY>
```

4. *Install Tailscale on Phone*
1. Link to Headscale:
    - Go to Accounts > 3 dots > Use an alternative server
    - Enter server URL from `/etc/headscale/config.yaml`

5. *Start NAS*
Start services in order:
```
bash
sudo systemctl restart smbd
sudo systemctl restart tailscaled
sudo systemctl restart headscale
```

*Extra: Accessing NAS on Mobile Data*
- Port forward local IP and port 8080 (TCP) for external access.
- This is done on the home router
```
```
