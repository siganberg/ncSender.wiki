# Headless Mode

Headless mode allows you to run ncSender as a network server without the desktop interface, accessible from any browser on your network.

![Headless Mode Browser](images/headless-browser-interface.png)
*Screenshot: ncSender running in browser via headless mode*

## What is Headless Mode?

Headless mode runs ncSender:
- Without the Electron desktop window
- As a background server process
- Accessible via web browser
- From any device on your network
- With full functionality

**Use cases:**
- Run on Raspberry Pi or low-power computer
- Access from tablet or phone
- Multiple users/devices viewing same machine
- Remote monitoring
- Shop computer without monitor

## Setting Up Headless Mode

### Prerequisites

- ncSender installed on host computer
- Host computer on same network as access devices
- Know host computer's IP address
- Configure remote control port in settings

### Configure Port (Before Headless Mode)

![Remote Control Port Setting](images/headless-port-setting.png)
*Screenshot: Remote control port in application settings*

1. Launch ncSender normally (desktop mode)
2. Open Settings > Application
3. Find "Remote Control Port"
4. Set port (default: 8090)
5. Note the port number
6. Close settings

> **Note:** Port change requires app restart to take effect

### Find Host Computer IP Address

**Windows:**
```cmd
ipconfig
```
Look for "IPv4 Address" (e.g., 192.168.1.100)

**macOS:**
```bash
ifconfig | grep "inet "
```
Or: System Preferences > Network

**Linux:**
```bash
ip addr show
```
Or:
```bash
hostname -I
```

![Finding IP Address](images/headless-find-ip.png)
*Screenshot: Finding IP address in terminal*

**Note the IP address** (e.g., 192.168.1.100)

## Launching Headless Mode

### macOS

Open Terminal and run:
```bash
/Applications/ncSender.app/Contents/MacOS/ncSender --headless
```

**Tips:**
- Keep Terminal window open (server runs here)
- Closing Terminal stops server
- Or run as background service (advanced)

![macOS Headless Launch](images/headless-macos-launch.png)
*Screenshot: Launching headless mode on macOS*

### Windows

Open Command Prompt and run:
```cmd
"C:\Program Files\ncSender\ncSender.exe" --headless
```

**Or create a shortcut:**
1. Right-click desktop > New > Shortcut
2. Enter: `"C:\Program Files\ncSender\ncSender.exe" --headless`
3. Name it "ncSender Headless"
4. Double-click to launch

**Tips:**
- Keep Command Prompt open
- Or run as Windows Service (advanced)

![Windows Headless Launch](images/headless-windows-launch.png)
*Screenshot: Launching headless mode on Windows*

### Linux / Raspberry Pi

**With AppImage:**
```bash
./ncSender-*.AppImage --headless
```

**Installed version:**
```bash
ncSender --headless
```

**Run in background:**
```bash
nohup ncSender --headless &
```

**Tips:**
- Use systemd for auto-start on boot
- Monitor with `ps aux | grep ncSender`

![Linux Headless Launch](images/headless-linux-launch.png)
*Screenshot: Launching headless mode on Linux*

### Verify Server is Running

After launching, you should see:
```
ncSender server running on port 8090
Access at: http://192.168.1.100:8090
```

Or similar message indicating server started.

## Accessing Headless Mode

### From Browser

On any device on the same network:

1. Open web browser (Chrome, Firefox, Safari, Edge, etc.)
2. Enter URL: `http://<host-ip>:<port>`
   - Example: `http://192.168.1.100:8090`
3. ncSender interface loads in browser
4. Use normally like desktop version

![Browser Access](images/headless-browser-access.png)
*Screenshot: Accessing ncSender in browser*

### Supported Browsers

**Recommended:**
- Chrome / Chromium
- Firefox
- Safari (macOS/iOS)
- Edge (Windows)

**Requirements:**
- Modern browser (last 2 years)
- JavaScript enabled
- WebSocket support
- WebGL for 3D visualizer

### Multiple Clients

Multiple devices can access simultaneously:
- View from tablet while working
- Monitor from phone
- Second screen on workshop computer
- All see same machine state

**Note:** Only one client should send commands to avoid conflicts

## Using Headless Mode

### Interface

The browser interface is identical to desktop:
- Same layout
- Same features
- Same controls
- Real-time updates

![Headless Interface](images/headless-interface-full.png)
*Screenshot: Full ncSender interface in browser*

### Connection

Controller connection configured as normal:
- USB connection on host computer
- Or Ethernet connection
- Configure in Settings
- Connection persists across browser sessions

### Touch Support

Works great on tablets:
- Touch-friendly buttons
- Swipe gestures
- Pinch to zoom visualizer
- Long-press support

![Tablet Interface](images/headless-tablet.png)
*Screenshot: ncSender on tablet in browser*

### Performance

**Good performance on:**
- Desktop browsers
- Modern tablets (iPad, Android)
- Recent smartphones

**May be slower on:**
- Older devices
- Complex G-code visualizations
- Multiple simultaneous clients

## Server-Only Mode (Without Electron)

For dedicated machines (Raspberry Pi, shop PC, NAS), you can run the server binary directly without the Electron wrapper. This uses less memory and is ideal for permanent installations.

### Locate the Server Binary

The server binary is bundled inside the installed application:

**macOS:**
```bash
/Applications/ncSender.app/Contents/Resources/server/NcSender.Server
```

**Windows:**
```cmd
"C:\Program Files\ncSender\resources\server\NcSender.Server.exe"
```

**Linux (installed via .deb):**
```bash
/opt/ncSender/resources/server/NcSender.Server
```

**Linux (AppImage — extract first):**
```bash
./ncSender-*.AppImage --appimage-extract
./squashfs-root/resources/server/NcSender.Server
```

### Run the Server

Simply execute the binary. It serves the API and the web UI on port 8090:

**macOS:**
```bash
/Applications/ncSender.app/Contents/Resources/server/NcSender.Server
```

**Windows:**
```cmd
"C:\Program Files\ncSender\resources\server\NcSender.Server.exe"
```

**Linux:**
```bash
/opt/ncSender/resources/server/NcSender.Server
```

Then open `http://<host-ip>:8090` in any browser.

### Systemd Service (Linux)

For auto-start on boot:

```ini
[Unit]
Description=ncSender Server
After=network.target

[Service]
Type=simple
User=youruser
ExecStart=/opt/ncSender/resources/server/NcSender.Server
WorkingDirectory=/opt/ncSender/resources/server
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo cp ncsender.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable ncsender
sudo systemctl start ncsender
```

### macOS Launch Agent

Create `~/Library/LaunchAgents/com.ncsender.server.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.ncsender.server</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Applications/ncSender.app/Contents/Resources/server/NcSender.Server</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

```bash
launchctl load ~/Library/LaunchAgents/com.ncsender.server.plist
```

### Windows Task Scheduler

1. Open Task Scheduler
2. Create Basic Task > "ncSender Server"
3. Trigger: "When the computer starts"
4. Action: Start a program
5. Program: `C:\Program Files\ncSender\resources\server\NcSender.Server.exe`
6. Finish

Or via command line:
```cmd
schtasks /create /tn "ncSender Server" /tr "\"C:\Program Files\ncSender\resources\server\NcSender.Server.exe\"" /sc onstart /ru SYSTEM
```

### Custom Port

Set the port via environment variable:

**macOS/Linux:**
```bash
PORT=9000 /opt/ncSender/resources/server/NcSender.Server
```

**Windows:**
```cmd
set PORT=9000
"C:\Program Files\ncSender\resources\server\NcSender.Server.exe"
```

## Advanced Configuration

### Custom Port

If port 8090 conflicts with other services:
1. Change in Settings > Application
2. Restart ncSender
3. Use new port in URL

**Common ports:**
- 8090 (default)
- 8080 (alternative)
- 3000 (alternative)
- Any unused port

### Firewall Configuration

**Windows Firewall:**
1. Windows Defender Firewall
2. Allow an app
3. Add ncSender
4. Allow port 8090

**macOS Firewall:**
1. System Preferences > Security & Privacy > Firewall
2. Firewall Options
3. Add ncSender
4. Allow incoming connections

**Linux:**
```bash
sudo ufw allow 8090/tcp
```

![Firewall Configuration](images/headless-firewall.png)
*Screenshot: Adding firewall rule*

### Static IP Address

For consistent access, set host computer to static IP:
- Avoids IP changing on DHCP renewal
- Easier to remember address
- Can bookmark in browser

**Configure in:**
- Router DHCP reservation
- Or computer network settings

### SSL/HTTPS (Advanced)

For encrypted access:
- Requires reverse proxy (nginx, Apache)
- SSL certificate
- Advanced networking knowledge
- Beyond scope of this guide

## Auto-Start on Boot

### Windows Service

Use NSSM (Non-Sucking Service Manager):
1. Download NSSM
2. Install ncSender as service
3. Configure to start on boot
4. Runs in background

### macOS Launch Agent

Create plist file for Launch Agent:
- Runs on login or boot
- Background service
- Requires scripting knowledge

### Linux Systemd

Create systemd service file:

```ini
[Unit]
Description=ncSender Headless
After=network.target

[Service]
Type=simple
User=youruser
ExecStart=/path/to/ncSender --headless
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl enable ncsender
sudo systemctl start ncsender
```

## Raspberry Pi Setup

Ideal for dedicated CNC control:

### Requirements

- Raspberry Pi 3/4/5
- Raspbian/Raspberry Pi OS
- Network connection
- USB for controller (or Ethernet controller)

### Installation

1. Download ARM64 build
2. Install ncSender
3. Configure connection
4. Set up headless mode
5. Configure auto-start

### Access

From workshop:
- Phone browser
- Tablet browser
- Laptop browser
- All access same Pi

![Raspberry Pi Setup](images/headless-raspberry-pi.png)
*Photo: Raspberry Pi running ncSender headless*

### Benefits

- Low power consumption
- Compact size
- Dedicated machine control
- No desktop environment needed
- Reliable operation

## Security Considerations

### Network Security

**Risks:**
- Anyone on network can access
- No authentication (currently)
- Commands can be sent

**Mitigations:**
- Use private network only
- Not exposed to internet
- Physical security of shop
- Known/trusted devices only

### Best Practices

- ✅ Use dedicated network/VLAN
- ✅ Don't expose to internet
- ✅ Keep software updated
- ✅ Monitor access logs
- ✅ Shut down when not needed

### Future Security

Potential future features:
- User authentication
- Password protection
- SSL/TLS encryption
- Access control lists
- Audit logging

## Troubleshooting

### Can't Access from Browser

**Check:**
- Server is running (Terminal/CMD window open)
- Correct IP address
- Correct port number
- Same network/WiFi
- Firewall not blocking
- Try http:// explicitly (not https://)

### Interface Loads but Won't Connect to Machine

**Check:**
- Controller connected to host computer
- Connection configured in Settings
- USB/Ethernet working on host
- Check Console for errors

### Slow Performance

**Try:**
- Close other browser tabs
- Use wired Ethernet (not WiFi)
- Simplify G-code (fewer lines)
- Use newer device
- Limit simultaneous clients

### Server Stops Running

**Causes:**
- Terminal/CMD window closed
- Host computer sleep mode
- Network connection lost
- Application crash

**Solutions:**
- Keep Terminal open
- Disable sleep mode
- Configure auto-start
- Monitor logs

### Browser Not Compatible

**Check:**
- Use modern browser
- Enable JavaScript
- Enable WebGL
- Try different browser

## Monitoring Headless Server

### Console Output

Watch Terminal/CMD window:
- Server status messages
- Connection events
- Error messages
- Client connections

![Server Console Output](images/headless-server-console.png)
*Screenshot: Server console showing activity*

### Logs

Server may write logs to:
- ncSender data directory
- Application logs folder
- Check for error messages

### Health Check

Test server is running:
```bash
curl http://localhost:8090
```

Should return HTML or status message.

## Stopping Headless Mode

### Normal Shutdown

**In Terminal/CMD window:**
- Press `Ctrl+C`
- Server shuts down gracefully
- Safe to close window

**From Browser:**
- May have shutdown button
- Check settings or menu

### Force Stop

**Find process:**

**Windows:**
```cmd
tasklist | findstr ncSender
taskkill /IM ncSender.exe /F
```

**macOS/Linux:**
```bash
ps aux | grep ncSender
kill <PID>
```

## Alternatives to Headless Mode

If headless mode doesn't suit your needs:

**Remote Desktop:**
- Access full desktop
- VNC, TeamViewer, Windows Remote Desktop
- More overhead, but familiar

**Web-Based Controllers:**
- cncjs
- Universal Gcode Sender
- Different software, web-first design

**Direct Connection:**
- Use ncSender desktop on workshop computer
- No network complexity

## Related Topics

- [Settings and Configuration](Settings-and-Configuration) - Configuring remote port
- [Connection Setup](Connection-Setup) - Connecting to controller
- [Getting Started](Getting-Started) - Initial installation
- [Troubleshooting](Troubleshooting) - Common issues
