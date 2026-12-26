# Connecting via SSH (Raspberry Pi 5)

Connecting securely using SSH to the Raspberry Pi 5 node allows you to control scripts remotely over a network connection, preventing the need for attaching dedicated displays to the drones or ground vehicles.

## 1. Prerequisites (Wi-Fi Pre-configuration)
If you followed the `Raspberry Pi Imager` steps correctly, the Pi should automatically connect to the preset Wi-Fi network that your PC is currently on.
Additionally, you should have specified the `hostname` (e.g., `arc-pi5.local`) and enabled the SSH service during flashing.

## 2. Find the IP Address (Optional)
Most routers support `mDNS`, meaning you don't even need the explicit IP address—you can connect simply via the Pi's hostname.
However, if you need the IP address directly:
- Check the team's admin router interface.
- Run `ping -c 4 <hostname>.local` on your host PC to see the resolved IP address.
- Use a network scanner like `nmap`.

## 3. Connect using SSH
Open a Linux or Windows terminal (WSL/Command Prompt) and run:

```bash
ssh <username>@<hostname>.local
# OR
ssh <username>@<pi5_ip_address>
```
> For example, `ssh ubuntu@arc-pi5.local`

1. You will be prompted with `Are you sure you want to continue connecting (yes/no/[fingerprint])?`. Type `yes`.
2. Input the password you configured during the image flashing step.

You are now logged into the Raspberry Pi 5.

## Using a Direct Ethernet Cable Connection
If no Wi-Fi is available and SSH is enabled on the Raspberry Pi:
1. Connect a standard Ethernet cable (Cat 5e/Cat 6) directly from the Raspberry Pi 5 to your computer’s Ethernet port.
2. The Pi defaults to link-local fallback addresses when no router DHPC is found.
3. Wait 1-2 minutes for the link-local IP (`169.254.x.x`) to assign.
4. Open the terminal and simply `ssh <username>@<hostname>.local`. The mDNS protocol works over direct Ethernet.

### Troubleshooting
- `ssh: connect to host arc-pi5.local port 22: Connection refused` — SSH was not enabled during OS setup, or the Pi 5's service crashed. You may need to manually enable it using a temporary monitor and keyboard via `sudo systemctl enable ssh` and `sudo systemctl start ssh`.
- `ssh: connect to host ... port 22: Connection timed out` — Your PC and the Pi 5 are not on the same local network subnet. Verify the router name, check the Pi's indicator lights, and make sure your firewall isn’t blocking outbound port 22 requests.

### Networking and Passwords for ARC Hardware are in the Google Drive
