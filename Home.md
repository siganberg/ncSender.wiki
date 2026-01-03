# ncSender Wiki

Welcome to the comprehensive user guide for ncSender, a lightweight G-code sender for GrblHAL CNC controllers.

## About ncSender

ncSender is a cross-platform CNC controller application that provides a clean, intuitive interface for controlling your GrblHAL-based CNC machine. It features real-time 3D toolpath visualization, USB/Ethernet connectivity, and advanced probing capabilities.

## Quick Navigation

### Getting Started
- [Getting Started](Getting-Started) - Installation and first-time setup
- [Connection Setup](Connection-Setup) - Configuring USB and Ethernet connections
- [User Interface Overview](User-Interface-Overview) - Understanding the main interface

### Operating Your CNC
- [Jogging Controls](Jogging-Controls) - Manual machine movement and control
- [Loading and Running G-code](Loading-and-Running-Gcode) - How to load and execute jobs
- [Probing and Auto-Zero](Probing-and-Auto-Zero) - Work coordinate setup and probing

### Interface Components
- [3D Visualizer](3D-Visualizer) - Understanding the toolpath preview
- [Console Panel](Console-Panel) - Command history and manual commands
- [Status Panel](Status-Panel) - Machine status and positioning
- [Control Panel](Control-Panel) - Job control and workspace management

### Advanced Features
- [Settings and Configuration](Settings-and-Configuration) - Application and firmware settings
- [Firmware Settings Browser](Firmware-Settings-Browser) - Managing GrblHAL parameters
- [Macros](Macros) - Creating and using custom command sequences
- [Headless Mode](Headless-Mode) - Running ncSender as a network server
- [Plugin Development Guide](Plugin-Development-Guide) - Creating custom plugins for ncSender

### Reference
- [API Reference](API-Reference) - REST API and WebSocket documentation for integrations
- [Button Interactions](Button-Interactions) - Click, long-press, and special actions
- [Keyboard Shortcuts](Keyboard-Shortcuts) - Speed up your workflow
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Tips and Tricks](Tips) - Platform-specific tips and configuration guides
- [FAQ](FAQ) - Frequently asked questions

## Current Limitations

Please be aware of these current limitations:

- **Metric Only**: ncSender currently only supports metric units (millimeters). Imperial units (inches) are not yet implemented.
- **Limit Switches Required**: Machines without physical limit switches are not yet supported, as some functionality relies on machine coordinate movement.
- **GRBL Compatibility**: Although ncSender may work with GRBL, it has not been thoroughly tested. Use with caution.
- **Hardware Tested**: ncSender has only been tested with the Sienci SLEB-EXT board (included with AltMill CNC) running grblHAL or sienciHAL firmware.

## Getting Help

For bug reports and feature requests, please visit the [GitHub Issues](https://github.com/siganberg/ncSender/issues) page (when available).

## Safety First

Always follow proper CNC safety practices:
- Ensure your machine is properly secured and calibrated
- Keep your work area clear
- Use appropriate safety equipment
- Never leave the machine unattended during operation
- Understand your controller's alarm codes
- Test new g-code with dry runs first
