# Firmware Settings Browser

The Firmware Settings Browser allows you to view and modify GrblHAL controller settings directly from ncSender.

![Firmware Settings Browser](images/firmware-settings-overview.png)
*Screenshot: Firmware settings tab showing parameters*

## Overview

GrblHAL controllers store configuration settings in EEPROM/flash memory. These settings control:
- Motor behavior (steps, speeds, acceleration)
- Machine limits and soft limits
- Homing configuration
- Probe settings
- Spindle parameters
- And much more

The Firmware Settings Browser provides a user-friendly interface to view and edit these settings without typing commands.

## Opening Firmware Settings

1. Click **gear icon** in toolbar
2. Click **"Firmware"** tab
3. Settings load from controller automatically

![Opening Firmware Settings](images/firmware-settings-open.png)
*Screenshot: Settings dialog with Firmware tab*

## Settings Display

### Settings List

The firmware settings appear as a list:
- **Setting Number**: $ followed by number (e.g., $100)
- **Current Value**: The active value
- **Description**: What the setting controls
- **Units**: mm, mm/min, mm/sec², etc.

![Settings List](images/firmware-settings-list.png)
*Screenshot: List of firmware parameters*

### Organization

Settings are grouped by function:
- **$0-$99**: General configuration
- **$100-$102**: Steps per mm (X, Y, Z)
- **$110-$112**: Max rate (X, Y, Z)
- **$120-$122**: Acceleration (X, Y, Z)
- **$130-$132**: Max travel (X, Y, Z)
- **And many more...**

### Search/Filter

Look for specific settings:
- Scroll through list
- Search by number ($100)
- Search by keyword (if supported)
- Jump to category

## Viewing Settings

### Reading Current Values

Each setting shows:
- Setting identifier ($100)
- Current value (200.000)
- Description ("X-axis steps per mm")
- Unit of measurement (steps/mm)

**Example:**
```
$100 = 200.000 steps/mm
X-axis steps per millimeter
```

### Understanding Descriptions

Descriptions explain:
- What the setting controls
- Valid range (if applicable)
- Default value (sometimes)
- Related settings

![Setting Description](images/firmware-settings-description.png)
*Screenshot: Setting with detailed description*

## Modifying Settings

### Editing a Value

![Editing Setting](images/firmware-settings-edit.png)
*Screenshot: Editing a firmware parameter*

**Steps:**
1. Find the setting to change
2. Click on the value field
3. Enter new value
4. Press Enter or click away
5. Value sent to controller immediately

**Confirmation:**
- Green highlight: Success
- Red highlight: Error
- Console shows command sent

### Validation

ncSender validates some entries:
- Must be numeric
- Reasonable ranges checked
- Invalid entries rejected
- Error message shown

### Immediate Application

**Important:** Changes take effect immediately:
- No "Save" button needed
- Controller updates setting
- Takes effect on next operation
- Some settings require restart

> **Warning:** Incorrect settings can cause machine malfunction. Only change if you understand the parameter.

## Common Firmware Settings

### Steps Per Millimeter ($100, $101, $102)

![Steps Per MM](images/firmware-settings-steps.png)
*Screenshot: Steps per mm settings*

**What it controls:** How many motor steps equal 1mm of travel

**Calculation:**
```
Steps/mm = (Motor steps per revolution × Microstepping) / (Belt pitch × Pulley teeth)

Example for GT2 belt with 20-tooth pulley, 1.8° stepper, 8x microstepping:
Steps/mm = (200 × 8) / (2 × 20) = 40 steps/mm
```

**Why important:**
- Critical for dimensional accuracy
- Wrong value = wrong sizes
- Must match mechanical setup

**Typical values:**
- Belt drive: 40-200 steps/mm
- Leadscrew: 200-400 steps/mm
- Ball screw: 400-800 steps/mm

### Max Rate ($110, $111, $112)

Maximum speed for each axis in mm/min.

**What it controls:** How fast axis can move

**Typical values:**
- **XY:** 3000-8000 mm/min (50-133 mm/sec)
- **Z:** 1000-3000 mm/min (16-50 mm/sec)

**Too high:** Motor stalls, missed steps
**Too low:** Slow rapids, long cycle times

**Setting it:**
1. Start conservative (3000 mm/min)
2. Increase gradually
3. Test with rapid moves
4. Listen for motor strain
5. Back off if stalling occurs

### Acceleration ($120, $121, $122)

How quickly machine can change speed (mm/sec²).

**What it controls:** Rate of speed change

**Typical values:**
- Light machines: 200-500 mm/sec²
- Heavy machines: 50-200 mm/sec²

**Too high:**
- Motors stall
- Machine shakes
- Mechanical stress

**Too low:**
- Slow acceleration
- Longer cycle times
- Rounded corners

**Finding right value:**
1. Start at 100 mm/sec²
2. Increase by 50 mm/sec²
3. Test with rapid direction changes
4. If stalling, reduce
5. Balance speed vs smoothness

### Max Travel ($130, $131, $132)

Maximum distance each axis can travel (mm).

**What it controls:** Soft limit boundaries

**Why important:**
- Prevents crashes beyond physical limits
- Must match actual machine
- Used with soft limits ($20)

**Setting it:**
1. Measure actual travel distance
2. Subtract small safety margin (5-10mm)
3. Enter values
4. Test with jogging

**Example:**
- Machine has 500mm X travel
- Set $130 = 490 (10mm safety margin)

![Max Travel Settings](images/firmware-settings-maxtravel.png)
*Screenshot: Max travel configuration*

### Homing Settings

**$22 - Homing Cycle Enable:**
- 0 = Disabled
- 1 = Enabled
- Requires limit switches

**$23 - Homing Dir Invert:**
- Bitmask for direction
- X=1, Y=2, Z=4 (add for multiple)
- Which way to search for switches

**$24 - Homing Feed Rate:**
- Speed during homing (mm/min)
- Slower = more accurate
- Typical: 500-1500 mm/min

**$25 - Homing Seek Rate:**
- Initial rapid search speed
- Faster than feed rate
- Typical: 1000-3000 mm/min

**$27 - Homing Pull-off:**
- Distance to back off switch (mm)
- Prevents constant triggering
- Typical: 1-5mm

![Homing Settings](images/firmware-settings-homing.png)
*Screenshot: Homing-related parameters*

### Soft Limits ($20)

Enable/disable soft limits:
- 0 = Disabled (motion beyond max travel allowed)
- 1 = Enabled (motion limited to max travel)

**When to enable:**
- Limit switches installed
- Max travel configured
- After initial setup

**When to disable:**
- No limit switches
- Initial machine setup
- Troubleshooting

### Probe Settings

**$6 - Probe Invert:**
- 0 = Normal
- 1 = Inverted
- Depends on probe type

**Other probe settings:**
- Vary by firmware version
- Check GrblHAL documentation

## Import/Export

### Exporting Settings

![Export Settings](images/firmware-settings-export.png)
*Screenshot: Export button*

Save current settings to file:

1. Click **"Export"** button
2. Choose location
3. Enter filename (e.g., `machine-settings-2024.txt`)
4. Click Save

**Use cases:**
- Backup before changes
- Document configuration
- Transfer to another machine
- Share with community

**File format:**
- Plain text
- One setting per line
- Includes comments
- Human-readable

**Example export file:**
```
$100=200.000
$101=200.000
$102=400.000
$110=5000.000
$111=5000.000
$112=2000.000
```

### Importing Settings

![Import Settings](images/firmware-settings-import.png)
*Screenshot: Import button*

Load settings from file:

1. Click **"Import"** button
2. Select settings file
3. Confirm import
4. Settings upload to controller

**Important:**
- ⚠️ Overwrites current settings
- Export current first as backup
- Verify source file is correct
- Test after importing

**When to import:**
- Restoring backup
- Setting up new controller
- Copying config to similar machine
- Recovering from bad settings

### Import/Export Tips

**Best practices:**
- Export before any changes
- Label files clearly
- Include date in filename
- Store in safe location
- Keep multiple backups

**File naming:**
```
machine-name-YYYY-MM-DD.txt
altmill-2024-10-14.txt
backup-before-speed-change.txt
```

## Advanced Settings

### Settings for Advanced Users

Some settings require deep understanding:
- Stepper driver timing
- Spindle PWM configuration
- I/O pin assignments
- Communication parameters

**Recommendation:** Don't change unless necessary and documented.

### Firmware-Specific Settings

Different firmware versions have different settings:
- GrblHAL has more settings than classic Grbl
- sienciHAL has Sienci-specific settings
- Check documentation for your firmware

### Data Fields (sienciHAL)

sienciHAL has additional data fields:
- Beyond standard $ settings
- Sienci-specific features
- May have separate interface
- Consult sienciHAL documentation

![Data Fields](images/firmware-settings-datafields.png)
*Screenshot: sienciHAL data fields (if applicable)*

## Resetting Settings

### Reset All Settings

From Console panel:
```
$RST=$
```
- Resets ALL settings to defaults
- Use with extreme caution
- Export current settings first

### Reset Specific Settings

```
$RST=#
```
- Resets specific parameter groups
- Less drastic than full reset
- Check documentation for # codes

### After Reset

After resetting:
1. Re-home machine (if applicable)
2. Import saved settings
3. Or manually reconfigure
4. Test all functions

## Troubleshooting

### Settings Won't Change

**Check:**
- Controller connected
- Not in alarm state
- Valid value entered
- Firmware supports setting

### Changes Don't Take Effect

**Try:**
- Disconnect and reconnect
- Restart controller
- Some settings need homing
- Check console for errors

### Lost Settings

**Recovery:**
1. Import backup file
2. Or manually re-enter
3. Or reset to defaults and reconfigure

### Can't Find Setting

**Possible reasons:**
- Not supported by firmware version
- Different setting number
- Feature not available
- Check firmware documentation

## Best Practices

### Before Making Changes

1. ✅ Export current settings (backup)
2. ✅ Understand what you're changing
3. ✅ Note original value
4. ✅ Research recommended values
5. ✅ Make one change at a time

### After Making Changes

1. ✅ Test incrementally
2. ✅ Verify with jogging
3. ✅ Listen for problems
4. ✅ Export new settings
5. ✅ Document what you changed

### Regular Maintenance

- Export settings monthly
- Label backups clearly
- Store in multiple locations
- Review settings periodically
- Update documentation

## Safety Considerations

**Critical settings:**
- Steps/mm: Wrong = dimensional errors
- Max rate: Too high = stalls/crashes
- Acceleration: Too high = mechanical stress
- Max travel: Wrong = crashes

**Always:**
- Start conservative
- Increase gradually
- Test thoroughly
- Have emergency stop ready
- Backup before changes

## Related Topics

- [Settings and Configuration](Settings-and-Configuration) - Application settings
- [Connection Setup](Connection-Setup) - Connecting to controller
- [Console Panel](Console-Panel) - Sending $ commands manually
- [Troubleshooting](Troubleshooting) - Firmware-related issues
