# Settings and Configuration

ncSender provides extensive configuration options for both the application and your CNC machine. This guide covers all available settings and how to configure them.

![Settings Dialog Overview](images/settings-overview.png)
*Screenshot: Main settings dialog with tabs*

## Opening Settings

Click the **gear icon** in the top toolbar to open the Settings dialog.

The settings are organized into tabs:
- **General**: Connection and basic settings
- **Application**: UI customization and behavior
- **Firmware**: GrblHAL/sienciHAL configuration

## General Settings

![General Settings Tab](images/settings-general.png)
*Screenshot: General settings showing connection options*

### Connection Settings

**Connection Type:**
- **USB**: Serial connection via USB cable
- **Ethernet**: Network connection via TCP/IP

**USB Configuration:**
- **USB Port**: Select serial port from dropdown
  - Refresh list if port doesn't appear
  - Common names: COM3 (Windows), /dev/tty.usbserial (macOS), /dev/ttyUSB0 (Linux)
- **Baud Rate**: Communication speed (default: 115200)
  - 9600, 19200, 38400, 57600, 115200, 230400
  - Must match controller configuration

![USB Port Selection](images/settings-usb-port.png)
*Screenshot: USB port dropdown with available ports*

**Ethernet Configuration:**
- **IP Address**: Controller's network IP (e.g., 192.168.1.100)
- **Port**: Network port (default: 23 for GrblHAL)
- Requires controller with network capability

![Ethernet Configuration](images/settings-ethernet.png)
*Screenshot: Ethernet settings with IP and port*

> **Note**: Connection settings require app restart or reconnection to take effect.

### Secondary Connection (Slave)

For multi-controller setups (advanced):
- Enable secondary connection
- Configure separate port/IP for second controller
- Useful for dual-gantry or tandem machines
- Commands sent to both controllers

## Application Settings

![Application Settings Tab](images/settings-application.png)
*Screenshot: Application settings showing theme and customization options*

### Display and Theme

**Theme:**
- **Light**: Light background, dark text
- **Dark**: Dark background, light text
- Toggle with sun/moon icon in toolbar
- Preference saved automatically

![Theme Comparison](images/theme-light-dark.png)
*Screenshot: Side-by-side comparison of light and dark themes*

**Accent Color:**
- Choose primary accent color for UI elements
- Affects buttons, borders, highlights
- Gradient effects use accent color
- Color picker or preset swatches

![Accent Color Picker](images/settings-accent-color.png)
*Screenshot: Color picker showing accent color selection*

**Gradient Colors:**
- Customize gradient start/end colors
- Used for buttons and highlighted elements
- Creates visual depth in UI

### Behavior Settings

**Remote Control Port:**
- Port for headless mode web server
- Default: 8090
- Change if port conflicts with other services
- Requires app restart to take effect

**Console Behavior:**
- Auto-scroll: Keeps console scrolled to bottom
- Command history size: Number of commands to remember
- Timestamp: Show timestamps on console messages

**Jog Settings:**
- Default step sizes (0.1, 1, 10)
- Default feed rates per step size
- Keyboard shortcuts enabled/disabled

### Machine Configuration

![Machine Configuration](images/settings-machine-config.png)
*Screenshot: Machine dimensions and orientation settings*

**Machine Dimensions:**
- **Grid Size X**: Maximum X travel (mm)
- **Grid Size Y**: Maximum Y travel (mm)
- **Z Max Travel**: Maximum Z travel (mm)
- Affects visualizer grid size
- Used for limit checking

**Machine Orientation:**
- Configure which direction is "home"
- Affects visualizer coordinate display
- Options: Front-left, front-right, back-left, back-right

### Safety Settings

**Homing:**
- Require homing on startup
- Prompt for homing if not homed
- Affects which operations are allowed

**Soft Limits:**
- Warn when approaching limits
- Prevent jog beyond configured dimensions
- Works with firmware soft limits

## Firmware Settings Browser

![Firmware Settings Browser](images/settings-firmware.png)
*Screenshot: Firmware settings tab showing GrblHAL parameters*

Access and modify GrblHAL controller settings directly from ncSender.

### Opening Firmware Settings

1. Open Settings dialog
2. Click **"Firmware"** tab
3. Settings load from controller

### Viewing Settings

**Settings List:**
- Shows all firmware parameters ($$)
- Organized by setting number
- Current values displayed
- Description for each setting

![Firmware Parameters List](images/firmware-parameters.png)
*Screenshot: List of firmware parameters with values and descriptions*

**Categories:**
- Step settings ($100-$102)
- Max rates ($110-$112)
- Accelerations ($120-$122)
- Travel ($130-$132)
- And many more...

### Modifying Settings

1. Find setting you want to change
2. Click to edit value
3. Enter new value
4. Press Enter or click away to save
5. Value sent to controller immediately

![Editing Firmware Setting](images/firmware-edit.png)
*Screenshot: Editing a firmware parameter value*

> **Warning**: Incorrect firmware settings can cause machine malfunction. Only change if you understand the parameter.

### Common Firmware Settings

**$100, $101, $102**: Steps per mm (X, Y, Z)
- How many motor steps equal 1mm of travel
- Critical for accuracy
- Depends on motors, drivers, mechanical setup

**$110, $111, $112**: Max rate (X, Y, Z)
- Maximum speed in mm/min
- Limits how fast axes can move
- Safety feature

**$120, $121, $122**: Acceleration (X, Y, Z)
- How quickly speed can change
- Affects smoothness and responsiveness
- Trade-off: speed vs mechanical stress

**$130, $131, $132**: Max travel (X, Y, Z)
- Maximum distance each axis can move
- Used for soft limits
- Should match physical machine

**$22**: Homing cycle
- Enable/disable homing ($22=1 enables)
- Requires limit switches

**$23**: Homing direction invert
- Which direction to search for limit switches
- Bitmask for X, Y, Z

**$27**: Homing pull-off
- Distance to back off from limit switch
- Prevents constant triggering

### Import/Export

![Import Export Buttons](images/firmware-import-export.png)
*Screenshot: Import and Export buttons for firmware settings*

**Export Settings:**
1. Click "Export" button
2. Save current firmware settings to file
3. Useful for backup or documentation

**Import Settings:**
1. Click "Import" button
2. Select previously exported file
3. Settings are uploaded to controller
4. Useful for restoring configuration or duplicating across machines

> **Caution**: Importing settings overwrites current configuration. Export current settings first as backup.

### Data Fields (sienciHAL)

sienciHAL firmware has additional custom data fields:
- Special parameters beyond standard GrblHAL
- Managed separately from $$ settings
- Accessed in firmware settings tab
- May include features specific to Sienci machines

## Applying Settings

**Immediate Apply:**
- Most settings take effect immediately
- Theme changes instant
- Color changes instant

**Requires Reconnection:**
- Connection settings (USB port, IP, baud rate)
- Must disconnect and reconnect

**Requires Restart:**
- Remote control port changes
- Some behavioral changes

**Requires Save:**
- Settings are automatically saved
- No manual save button needed
- Persists across application restarts

## Resetting to Defaults

### Application Defaults

Currently no "reset all" button. To reset:
- Manually change settings back to defaults
- Or delete settings file (see Data Storage below)

### Firmware Defaults

From Console panel:
- Send `$RST=$` to reset all settings
- Send `$RST=#` to reset specific parameters
- Be careful - this affects machine behavior!

## Data Storage

Settings are stored per-platform:
- **macOS**: `~/Library/Application Support/ncSender/`
- **Windows**: `%APPDATA%/ncSender/`
- **Linux / Raspberry Pi**: `~/.config/ncSender/`

Files include:
- `settings.json`: Application settings
- `connection.json`: Connection configuration
- Other configuration files

## Headless Mode Configuration

![Headless Mode Access](images/headless-browser.png)
*Screenshot: ncSender running in browser via headless mode*

For running ncSender as a network server:

**Enable headless mode:**
```bash
# macOS
/Applications/ncSender.app/Contents/MacOS/ncSender --headless

# Windows
"C:\Program Files\ncSender\ncSender.exe" --headless

# Linux
./ncSender-*.AppImage --headless
```

**Access from browser:**
- Open `http://<machine-ip>:8090`
- Replace <machine-ip> with your server's IP
- Use configured remote control port

**Headless Settings:**
- Set remote control port in Application settings
- Configure before launching in headless mode
- All other settings work same as desktop mode

## Troubleshooting Settings

### Settings not saving

**Check:**
- Application has write permissions to data folder
- Disk space available
- Settings file not locked by another process

### Settings reset after restart

**Possible causes:**
- Settings file corrupted
- Write permissions issue
- Application not closing cleanly

**Solution:**
- Check file permissions on data folder
- Look for .backup files
- Reinstall application if persistent

### Can't connect after changing connection settings

**Try:**
- Revert to previous settings
- Verify controller is powered on
- Check cable/network connection
- Try default baud rate (115200)

### Firmware settings won't apply

**Check:**
- Controller is connected
- Controller is not in alarm state
- Settings are within valid ranges
- Firmware version supports the setting

## Best Practices

### Backups

Regularly backup:
- Firmware settings (export)
- Settings folder (copy to safe location)
- Especially before major changes

### Documentation

Keep notes on:
- Machine-specific settings
- Custom configurations
- Why you changed specific parameters

### Testing

After changing settings:
- Test with slow speeds first
- Verify behavior matches expectations
- Have stop button ready
- Start with conservative values

### Version Control

When updating ncSender:
- Export firmware settings first
- Note current application settings
- Test new version before critical work

## Advanced Configuration

### Custom Keybindings

Currently not available through UI. May be added in future version.

### Macros

See [Macros](Macros) page for creating custom command sequences.

### Multiple Machine Profiles

Currently not supported. Workaround:
- Keep separate exports of firmware settings
- Import appropriate settings when switching machines
- Or use separate installations in different folders

## Related Topics

- [Firmware Settings Browser](Firmware-Settings-Browser) - Detailed firmware configuration
- [Connection Setup](Connection-Setup) - Initial connection configuration
- [Headless Mode](Headless-Mode) - Network server setup
- [Troubleshooting](Troubleshooting) - Common issues and solutions
