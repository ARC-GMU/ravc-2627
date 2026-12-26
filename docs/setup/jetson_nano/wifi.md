# Connecting Jetson Nano to Wi-Fi

This guide outlines how to connect the Jetson Nano to a Wi-Fi network from the command line, which is useful when working via SSH (e.g., connected over USB) or directly through a headless terminal.

## Prerequisites

- Physical access to the Jetson Nano or an existing SSH connection (e.g., via USB-C).
- A compatible Wi-Fi module installed (e.g., Intel 8265, Edimax EW-7811Un) and the corresponding antennas attached.

## Steps to Connect

1. **Access the Terminal**: 
   Either open a terminal directly on the Jetson Nano or SSH into it via USB (`ssh <username>@192.168.55.1`).

2. **Check Wi-Fi Interface Status**:
   First, verify that the Wi-Fi interface (usually `wlan0`) is recognized and active.
   ```bash
   nmcli d
   ```
   You should see `wlan0` listed with a status (e.g., `disconnected`, `unmanaged`, or `connected`). If it says `unmanaged`, there might be an issue with NetworkManager managing your Wi-Fi interface.

3. **Turn Wi-Fi Radio On (if needed)**:
   Ensure the Wi-Fi radio is not disabled.
   ```bash
   nmcli r wifi on
   ```

4. **Scan for Available Networks**:
   To see nearby networks and their signal strengths, run:
   ```bash
   nmcli d wifi list
   ```

5. **Connect to the Network**:
   Connect to your desired network (SSID) using its password.
   ```bash
   sudo nmcli d wifi connect <SSID> password <password>
   ```
   *Note: Replace `<SSID>` with your network's name and `<password>` with the Wi-Fi password.*

6. **Verify the Connection**:
   Check if you are successfully connected:
   ```bash
   nmcli connection show
   ```
   Or explicitly check your new Wi-Fi IP address:
   ```bash
   ip a show wlan0
   ```
   Look for the `inet` address under the `wlan0` block to see your assigned IP.

## Troubleshooting

- **No `wlan0` Interface:** Ensure your Wi-Fi card/dongle is properly connected. Run `lsusb` (for USB dongles) or `lspci` (for M.2 cards) to verify the hardware is detected.
- **Connection Fails or Drops:** Double-check the network SSID and password. Sometimes restarting NetworkManager helps:
  ```bash
  sudo systemctl restart NetworkManager
  ```
- **"Unmanaged" Interface:** If the device status is unmanaged, you may need to edit `/etc/NetworkManager/NetworkManager.conf` to set `managed=true` and then restart the service.
