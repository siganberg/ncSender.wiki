# ncSender Wiki Images

This directory contains screenshots and images for the ncSender wiki documentation.

## Adding Screenshots

When adding screenshots to the wiki:

1. **Naming Convention:**
   - Use descriptive, lowercase names with hyphens
   - Example: `control-panel-homing.png`
   - Match the filename referenced in the wiki markdown

2. **Image Format:**
   - Preferred: PNG for UI screenshots
   - JPG for photos
   - SVG for diagrams (if applicable)

3. **Image Size:**
   - Keep width between 800-1200px for clarity
   - Compress images to reduce file size
   - Ensure text is readable

4. **Quality:**
   - Use high-DPI displays when possible (Retina, HiDPI)
   - Clean interface (close unnecessary windows)
   - Highlight relevant areas with boxes or arrows if needed

## Required Screenshots by Page

### Home
- N/A (overview page)

### Getting Started
- `getting-started-first-launch.png` - Initial setup dialog
- `getting-started-usb-setup.png` - USB connection configuration
- `getting-started-ethernet-setup.png` - Ethernet configuration
- `getting-started-connected.png` - Successfully connected interface

### Button Interactions
- `button-interactions-short-press.png` - Short press example
- `button-interactions-long-press.png` - Long press with progress bar
- `button-interactions-deadman.png` - Dead-man switch example
- `button-interactions-progress.png` - Various progress indicators

### Jogging Controls
- `jogging-controls-overview.png` - Full jog panel
- `jogging-controls-xy-pad.png` - XY joystick buttons
- `jogging-controls-z-buttons.png` - Z axis controls
- `jogging-controls-step-size.png` - Step size selector
- `jogging-controls-feed-rate.png` - Feed rate input
- `jogging-controls-center-stop.png` - Center stop button highlighted

### Probing and Auto-Zero
- `probing-dialog.png` - Full probe dialog
- `probing-types.png` - Probe type selection
- `probing-visualizer.png` - Probe visualizer with corner selection
- `probing-connection-test.png` - Connection test toggle
- `probing-z-only.png` - Z probing setup
- `probing-xyz-corner.png` - XYZ corner probing
- `probing-parameters.png` - Probe parameter settings

### 3D Visualizer
- `visualizer-overview.png` - Main visualizer view
- `visualizer-loaded-gcode.png` - G-code loaded and displayed
- `visualizer-view-buttons.png` - View control buttons
- `visualizer-3d-view.png` - 3D isometric view
- `visualizer-top-view.png` - Top orthographic view
- `visualizer-tool-legend.png` - Tool color legend
- `visualizer-during-job.png` - Real-time job execution

### Console Panel
- `console-panel.png` - Console panel overview
- `console-message-types.png` - Different message colors/types
- `console-input.png` - Command input field
- `console-gcode-debug.png` - G-code execution in console
- `console-error-code.png` - Error message example
- `console-alarm.png` - Alarm message
- `console-machine-state.png` - Machine state response
- `console-clear.png` - Clear button
- `console-autoscroll.png` - Auto-scroll behavior
- `console-copy.png` - Text selection

### Control Panel
- `control-panel-overview.png` - Full control panel
- `control-panel-homing.png` - Homing buttons
- `control-panel-home-split.png` - Individual axis home buttons
- `control-panel-zero.png` - Work zero buttons
- `control-panel-corners.png` - Corner position buttons
- `control-panel-park.png` - Park position button
- `control-panel-job.png` - Job control buttons (run, pause, stop)
- `control-panel-workspace.png` - Workspace selector dropdown
- `control-panel-status.png` - Status indicators
- `control-panel-interactions.png` - Button interaction summary
- `control-panel-work-zero-concept.png` - Diagram of work vs machine coordinates
- `control-panel-multiple-workspaces.png` - Multiple workspace diagram

### Settings and Configuration
- `settings-overview.png` - Settings dialog with tabs
- `settings-general.png` - General settings tab
- `settings-usb-port.png` - USB port selection
- `settings-ethernet.png` - Ethernet configuration
- `settings-application.png` - Application settings
- `theme-light-dark.png` - Light vs dark theme comparison
- `settings-accent-color.png` - Color picker
- `settings-machine-config.png` - Machine dimensions
- `settings-firmware.png` - Firmware settings browser
- `firmware-parameters.png` - Firmware parameters list
- `firmware-edit.png` - Editing firmware setting
- `firmware-import-export.png` - Import/Export buttons
- `headless-browser.png` - Headless mode in browser

### Troubleshooting
- `troubleshooting-overview.png` - Common problem areas
- `troubleshooting-usb-port.png` - USB port issues
- `troubleshooting-usb-power.png` - USB power settings
- `troubleshooting-alarm.png` - Alarm state
- `troubleshooting-homing.png` - Homing required indicator
- `troubleshooting-direction.png` - Direction invert settings
- `troubleshooting-toolpath.png` - Incorrect toolpath
- `troubleshooting-probe.png` - Probe connection test
- `troubleshooting-probe-type.png` - Probe type selection
- `troubleshooting-error-codes.png` - Error code in console

## Screenshot Tips

### UI Screenshots
- Use default or common themes
- Show relevant context (don't crop too tightly)
- Ensure buttons and text are clearly visible
- Avoid personal information

### Annotations
- Use red or accent color for highlights
- Add arrows or boxes to draw attention
- Keep annotations minimal
- Use consistent style

### Consistency
- Same window size when possible
- Same zoom level for similar screenshots
- Same theme throughout (or show both)
- Clean, organized workspace

## Tools for Screenshots

**macOS:**
- Cmd+Shift+4 (select area)
- Cmd+Shift+5 (screenshot tool)
- Preview for annotations

**Windows:**
- Snipping Tool
- Win+Shift+S (Snip & Sketch)
- Paint for annotations

**Linux:**
- gnome-screenshot
- Spectacle (KDE)
- Flameshot (with annotations)

**Cross-platform:**
- OBS Studio (for recordings)
- ShareX (Windows)
- Greenshot (Windows/Mac)

## Image Optimization

Before committing images:
- Use PNG for screenshots
- Compress with tools like:
  - TinyPNG (online)
  - ImageOptim (macOS)
  - PNGGauntlet (Windows)
  - optipng (command line)

## Questions?

For questions about screenshots or image requirements, please open an issue on the GitHub repository.
