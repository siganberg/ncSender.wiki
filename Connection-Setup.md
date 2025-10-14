# Connection Setup

This guide covers configuring and troubleshooting connections between ncSender and your CNC controller.

![Connection Setup Overview](images/connection-setup-overview.png)
*Screenshot: Connection settings dialog*

## Connection Types

ncSender supports two connection methods:
- **USB Serial**: Direct USB cable connection
- **Ethernet/Network**: TCP/IP network connection

## USB Serial Connection

### Hardware Requirements

- USB cable (data-capable, not charge-only)
- USB port on computer
- Serial port on controller (often USB-B connector)
- Compatible USB-to-Serial chipset (FTDI, CH340, CP2102, etc.)

![USB Connection Hardware](images/connection-usb-hardware.png)
*Photo: USB cable connected to controller*

### Configuration Steps

1. **Connect Hardware:**
   - Plug USB cable into controller
   - Plug other end into computer
   - Power on controller
   - Wait for computer to recognize device

2. **Install Drivers (if needed):**

   **Windows:**
   - Most modern controllers use CH340 or FTDI chips
   - Windows usually installs drivers automatically
   - If not, download from manufacturer:
     - CH340: Search "CH340 driver download"
     - FTDI: https://ftdichip.com/drivers/
     - CP2102: Search "CP2102 driver download"
   - Restart computer after driver installation

   **macOS:**
   - Usually no drivers needed
   - Some CH340 chips may require driver
   - Check System Preferences > Security if driver blocked

   **Linux:**
   - Drivers typically built into kernel
   - May need to add user to dialout group:
     ```bash
     sudo usermod -a -G dialout $USER
     ```
   - Log out and back in for changes to take effect

3. **Open ncSender Settings:**
   - Click gear icon in toolbar
   - Go to General tab
   - Select "USB" as connection type

![USB Settings](images/connection-usb-settings.png)
*Screenshot: USB connection type selected*

4. **Select Port:**
   - Click USB Port dropdown
   - Look for your controller's port:
     - **Windows**: `COM3`, `COM4`, etc.
     - **macOS**: `/dev/tty.usbserial-*` or `/dev/cu.usbserial-*`
     - **Linux**: `/dev/ttyUSB0`, `/dev/ttyACM0`, etc.
   - Avoid Bluetooth ports (macOS)
   - Click refresh if port not visible

![USB Port Selection](images/connection-usb-port-select.png)
*Screenshot: Port dropdown with available ports*

5. **Set Baud Rate:**
   - Default: **115200** (most common for GrblHAL)
   - Other options: 9600, 19200, 38400, 57600, 230400
   - Must match controller's configuration
   - Check controller documentation if unsure

6. **Save and Connect:**
   - Click Save
   - ncSender attempts connection
   - Watch for "Connected" status

![Connected Successfully](images/connection-success.png)
*Screenshot: Successful connection with green status*

### USB Troubleshooting

**Port doesn't appear:**
- Unplug and replug USB cable
- Try different USB port on computer
- Check Device Manager (Windows) or System Information (macOS)
- Install/update drivers
- Test with different USB cable

**Connection fails:**
- Wrong baud rate (try 115200 first)
- Cable is charge-only (try different cable)
- Controller not powered
- Another program using the port (close other CNC software)
- Incorrect drivers

**Random disconnections:**
- Poor quality USB cable
- USB cable too long (try shorter cable)
- Electrical interference (route away from spindle/VFD)
- USB power management (disable in Windows settings)
- Loose connections

## Ethernet Connection

### Hardware Requirements

- Controller with Ethernet capability (not all GrblHAL controllers have this)
- Network cable (Cat5e or better)
- Router or switch (or direct connection)
- Both devices on same network

![Ethernet Connection](images/connection-ethernet-hardware.png)
*Photo: Ethernet cable connected to controller*

### Network Setup

1. **Configure Controller Network:**
   - Controller must be configured for network operation
   - May need to set static IP or use DHCP
   - Consult controller documentation
   - Note the IP address and port

   **Common GrblHAL network ports:**
   - Port 23 (Telnet-style, most common)
   - Port 8080 (WebSocket, some controllers)
   - Check your controller's documentation

2. **Verify Network Connectivity:**

   Open terminal/command prompt and ping controller:
   ```bash
   # Replace with your controller's IP
   ping 192.168.1.100
   ```

   Should see replies if network is working:
   ```
   Reply from 192.168.1.100: bytes=32 time<1ms TTL=64
   ```

![Network Test](images/connection-ethernet-ping.png)
*Screenshot: Successful ping test*

3. **Open ncSender Settings:**
   - Click gear icon in toolbar
   - Go to General tab
   - Select "Ethernet" as connection type

4. **Enter Connection Details:**
   - **IP Address**: Controller's IP (e.g., 192.168.1.100)
   - **Port**: Usually 23 for GrblHAL
   - Verify with controller documentation

![Ethernet Settings](images/connection-ethernet-settings.png)
*Screenshot: Ethernet configuration with IP and port*

5. **Save and Connect:**
   - Click Save
   - ncSender attempts connection
   - Watch for "Connected" status

### Finding Controller IP Address

**If using DHCP (dynamic IP):**
- Check router's DHCP client list
- Look for device name matching controller
- Note assigned IP address

**If using static IP:**
- Check controller configuration
- May be shown on controller display
- Consult documentation

**Network scanning (advanced):**
```bash
# Scan local network (Linux/macOS with nmap)
nmap -sn 192.168.1.0/24

# Windows - use Advanced IP Scanner (download separately)
```

### Ethernet Troubleshooting

**Can't connect:**
- Verify IP address is correct
- Check port number (usually 23)
- Firewall blocking connection (disable temporarily to test)
- Controller not configured for network
- Wrong network (ensure same subnet)

**Ping works but ncSender doesn't connect:**
- Wrong port number
- Firewall blocking specific port
- Controller network mode not enabled
- Try telnet test: `telnet 192.168.1.100 23`

**Connection drops:**
- Network cable quality
- Switch/router issues
- Network congestion
- Check for duplicate IP addresses

## Secondary Connection (Slave)

For advanced setups with multiple controllers (dual-gantry, tandem machines).

![Secondary Connection](images/connection-secondary.png)
*Screenshot: Secondary connection settings*

### Configuration

1. **Enable Secondary Connection:**
   - In Settings > General
   - Check "Enable Slave Connection"

2. **Configure Second Connection:**
   - Can be USB or Ethernet
   - Independent of primary connection
   - Configure same as primary

3. **Behavior:**
   - All commands sent to both controllers
   - Both must respond for operation to continue
   - Used for synchronized multi-controller setups

### Use Cases

- Dual-gantry machines (one controller per gantry)
- Tandem machines working in sync
- Master/slave motor control

> **Note**: This is an advanced feature. Most users only need one connection.

## Connection Settings Best Practices

### USB Recommendations

- **Use quality cables**: Shielded, data-capable
- **Keep cables short**: Under 6 feet when possible
- **Route away from noise**: Separate from spindle and VFD cables
- **Use ferrite beads**: Add to both ends if interference issues
- **Avoid USB hubs**: Direct connection to computer preferred

### Ethernet Recommendations

- **Static IP preferred**: Easier to reconnect, no DHCP issues
- **Document IP address**: Write it down or label controller
- **Quality cable**: Cat5e or Cat6
- **Direct connection okay**: Can connect directly (no router) if needed
- **Firewall rules**: Create rules for consistent access

### General Tips

- **Test connection before important work**: Verify stable
- **Have backup method**: USB and Ethernet if both available
- **Note your settings**: Document configuration for future reference
- **Update firmware**: Keep controller firmware current
- **Check compatibility**: Ensure controller supports your connection type

## Verifying Connection

After connecting successfully:

1. **Check Status:**
   - "Connected" indicator should be green
   - Machine state shown (Idle, Alarm, etc.)

2. **Send Test Command:**
   - Open Console panel
   - Type `?` and press Enter
   - Should see status report

3. **Test Movement:**
   - Home machine (if equipped with limit switches)
   - Jog small distance
   - Verify machine responds

![Connection Verification](images/connection-verification.png)
*Screenshot: Successfully connected with status showing*

## Changing Connections

To switch connection types:

1. Disconnect current connection (if connected)
2. Open Settings > General
3. Change connection type
4. Configure new settings
5. Save and reconnect

**Note**: Settings are saved, so you can switch back easily.

## Wireless Connections

Some controllers support WiFi:
- Configure WiFi in controller settings first
- Use Ethernet connection type in ncSender
- Enter WiFi IP address
- Same as wired Ethernet otherwise

**WiFi considerations:**
- May be less reliable than wired
- Latency can affect performance
- Interference from other devices
- Test thoroughly before production use

## Multiple Machines

To use ncSender with multiple machines:

### Option 1: Change Connection
- Disconnect from current machine
- Change port/IP in settings
- Connect to different machine

### Option 2: Multiple Instances (Advanced)
- Install ncSender in different folders
- Each has own settings
- Can run simultaneously (different machines)

### Option 3: Export/Import Settings
- Export firmware settings before switching
- Import when connecting to each machine
- Quick way to maintain machine-specific configs

## Related Topics

- [Getting Started](Getting-Started) - First-time setup
- [Settings and Configuration](Settings-and-Configuration) - Detailed settings
- [Troubleshooting](Troubleshooting) - Connection problems
- [Console Panel](Console-Panel) - Testing connection with commands
