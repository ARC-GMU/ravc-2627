# Hardware Setup: Jetson Nano (SSH Connection)

This guide covers how to connect to the Jetson Nano, which is commonly used as a compute resource onboard our vehicles.

## Connecting via USB-C (Direct Connection)

When you connect the Jetson Nano directly to your host computer via its Micro-USB/USB-C (data) port, it creates a virtual network interface. This is the most reliable way to connect if you don't know the Jetson's Wi-Fi IP address or if the Wi-Fi is down.

1. **Connect the Cable**: Plug a data-capable USB cable from your computer to the Jetson Nano's USB Device port.
2. **Power On**: Ensure the Jetson Nano is powered on.
3. **Wait for Boot**: Give the device a minute or two to fully boot up.
4. **SSH into the Jetson**:
   Open a terminal on your host Linux machine and run:
   ```bash
   ssh <username>@192.168.55.1
   ```
   > **Note:** Replace `<username>` with the actual username configured on the Jetson Nano (often `jetson`, `nano`, or part of the team setup).

If prompted, accept the ECDSA key fingerprint by typing `yes`, and then enter the password.

## Connecting via Wi-Fi (SSH)

Once the Jetson Nano is connected to a local Wi-Fi network (or a router set up by the team), you can connect to it wirelessly. This is preferred during active testing, such as when the UAV or UGV is moving.

1. **Find the IP Address**: 
   - If you are connected via USB (as shown above), run `ip a` or `ifconfig` on the Jetson to find its `wlan0` IP address.
   - Alternatively, check the team's router access panel for connected devices.
2. **Ensure Same Network**: Your host computer must be on the same Wi-Fi network as the Jetson Nano.
3. **SSH into the Jetson**:
   Open a terminal and run:
   ```bash
   ssh <username>@<jetson_wifi_ip_address>
   ```

### Troubleshooting SSH

- **Connection Refused**: Ensure the SSH service is running on the Jetson (`sudo systemctl status ssh`).
- **No Route to Host**: You are either not on the same Wi-Fi network, the Jetson Nano is not connected to the Wi-Fi, or you have typed the wrong IP address.
- **Port Permission Denied (USB-C)**: Ensure your host machine recognizes the USB network bridging. Running `ip a` on your local Linux machine should show a new interface with an IP in the `192.168.55.x` range.

## Networking and Passwords for ARC Hardware are in the Google Drive
