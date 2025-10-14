# Getting Started with ncSender

This guide will help you install and configure ncSender for the first time.

## Installation

### Download

Download the appropriate installer for your operating system from the [Releases page](https://github.com/siganberg/ncSender/releases):

- **macOS**: `.dmg` file
- **Windows**: `.exe` installer
- **Linux**: `.AppImage` or `.deb` package
- **Raspberry Pi**: ARM64 `.deb` or `.AppImage`

### Platform-Specific Installation

#### macOS
1. Open the `.dmg` file
2. Drag ncSender to your Applications folder
3. Right-click the app and choose "Open" (first time only, to bypass Gatekeeper)
4. Click "Open" again in the security dialog

#### Windows
1. Run the `.exe` installer
2. Follow the installation prompts
3. You may see a SmartScreen warning for unsigned apps - click "More info" then "Run anyway"

#### Linux
**AppImage:**
1. Mark the file as executable: `chmod +x ncSender-*.AppImage`
2. Run the AppImage: `./ncSender-*.AppImage`

**Deb Package:**
1. Install: `sudo dpkg -i ncSender-*.deb`
2. If dependencies are missing: `sudo apt-get install -f`

## First Launch

When you launch ncSender for the first time, you'll see a setup dialog that guides you through:

1. **Connection Type**: Choose USB or Ethernet
2. **Port/Address**: Select your controller's port or enter IP address
3. **Baud Rate** (USB) or **Port** (Ethernet): Configure connection speed or network port

### USB Setup

1. Select "USB" as connection type
2. Choose your controller's serial port from the dropdown
   - Common names: `/dev/tty.usbserial-*` (macOS), `COM3` (Windows), `/dev/ttyUSB0` (Linux)
3. Set baud rate (default: 115200)
4. Click "Save" to connect

> **Tip**: If you don't see your port, try unplugging and replugging the USB cable, then refresh the port list.

### Ethernet Setup

1. Select "Ethernet" as connection type
2. Enter your controller's IP address
3. Enter the port number (GrblHAL default: usually 23)
4. Click "Save" to connect

> **Note**: Your controller must be configured for network connectivity and both devices must be on the same network.

## Initial Connection

After configuring your connection settings:

1. ncSender will attempt to connect to your controller
2. You should see "Connected" status in the interface
3. The machine status will display in the Status Panel
4. If connection fails, see [Troubleshooting](Troubleshooting)

## Homing Your Machine

Most operations in ncSender require a homed machine:

1. Click the "Home" button in the Control Panel
2. Hold for 1 second to trigger homing
3. Wait for all axes to complete homing
4. The "Needs Homing" indicator will disappear

> **Important**: Homing requires limit switches. See [Current Limitations](Home#current-limitations) for more information.

## Loading Your First G-code File

1. Click the "Load G-code" button in the Visualizer panel
2. Select a G-code file from your computer
3. The 3D toolpath preview will appear
4. Verify the toolpath looks correct before running

## Running Your First Job

1. Ensure the machine is homed
2. Set your work offsets (see [Probing and Auto-Zero](Probing-and-Auto-Zero))
3. Verify the correct workspace is selected (G54-G59)
4. Click "Run" to start the job
5. Use "Pause" or "Stop" if needed during the job

## Next Steps

- Learn about [Button Interactions](Button-Interactions) for advanced features
- Explore [Jogging Controls](Jogging-Controls) for manual movement
- Set up [Probing and Auto-Zero](Probing-and-Auto-Zero) for work coordinate setting
- Configure [Settings](Settings-and-Configuration) to customize your experience

## Data Storage

ncSender stores settings and G-code files in platform-specific locations:

- **macOS**: `~/Library/Application Support/ncSender/`
- **Windows**: `%APPDATA%/ncSender/`
- **Linux / Raspberry Pi**: `~/.config/ncSender/`

These folders are created automatically and persist across updates.
