# Flashing a Raspberry Pi 5

This guide explains how to install the operating system for a Raspberry Pi 5. Since our main development target is Linux (and Ubuntu 22.04/24.04 LTS), we recommend installing an official Ubuntu image. However, Debian-based Raspberry Pi OS is also acceptable for some uses.

## Prerequisites
- A MicroSD card (Minimum 16GB, 32GB+ recommended)
- A MicroSD card reader connected to your PC
- **Raspberry Pi Imager** software

## 1. Preparing the Tool
1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/). It is available for Linux, Windows, and macOS.
2. Open the Imager.

## 2. Selecting OS & Storage
1. Click **CHOOSE DEVICE** and select `Raspberry Pi 5`.
2. Click **CHOOSE OS**
   - Head to `Other general-purpose OS` > `Ubuntu`.
   - Select `Ubuntu 22.04.x LTS (64-bit)` or `Ubuntu 24.04.x LTS (64-bit)`, using the Server variant if deploying headless.
3. Click **CHOOSE STORAGE** and pick your attached MicroSD card. Ensure it is the correct drive to avoid overwriting your own system disk!

## 3. Configuring Advanced Settings (Headless Setup)
Since most Pi instances are deployed onto the vehicles headlessly, you can pre-configure the Wi-Fi and SSH settings so you won't need an external monitor:

1. Click **NEXT** and a prompt asking `Would you like to apply OS customisation settings?` will appear. Select **Edit Settings**.
2. **General Tab**:
   - Set a custom hostname (e.g., `arc-pi5`).
   - Set a username and password (refer to the team's standard credential sheet in Google Drive).
   - Configure wireless LAN setup. Insert the team's router SSID and password here.
3. **Services Tab**:
   - Enable SSH (`Use password authentication`).
4. Click **SAVE**.

## 4. Flash and Boot
1. Click **YES** to format and apply the OS.
2. Once the flash succeeds (usually < 5 minutes), remove the MicroSD card and insert it into the slot underneath the Raspberry Pi 5.
3. Connect the Pi 5 to power (USB-C 5V/5A power supply is recommended).
4. Give the Pi a few minutes to boot and connect to the configured network.
