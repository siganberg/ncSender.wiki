# Status Panel

The Status Panel displays real-time information about your machine's position, state, and operating parameters.

![Status Panel Overview](images/status-panel-overview.png)
*Screenshot: Complete status panel showing all information*

## Overview

The Status Panel is located in the right-side panel and displays:
- Current tool position (work and machine coordinates)
- Machine state (Idle, Run, Alarm, etc.)
- Feed rate and overrides
- Spindle speed and overrides
- Current tool number
- Buffer state

## Position Display

### Work Coordinates (WPos)

![Work Coordinates](images/status-panel-work-coords.png)
*Screenshot: Work coordinates display*

Shows position relative to current work zero:
- **X**: Horizontal position (left/right)
- **Y**: Horizontal position (front/back)
- **Z**: Vertical position (up/down)

**Example:**
```
X: 25.000
Y: 30.000
Z: -5.000
```
- Tool is 25mm to the right of work zero
- Tool is 30mm behind work zero
- Tool is 5mm below work zero (cutting into material)

### Machine Coordinates (MPos)

![Machine Coordinates](images/status-panel-machine-coords.png)
*Screenshot: Machine coordinates display*

Shows absolute position from machine home:
- Reference point set by homing cycle
- Never changes (unlike work coordinates)
- Useful for troubleshooting and absolute positioning

**Example:**
```
MPos:
X: 100.000
Y: 150.000
Z: 45.000
```

### Coordinate Display Modes

Toggle between display modes (if supported):
- Work coordinates only (most common)
- Machine coordinates only
- Both simultaneously

## Machine State

![Machine State](images/status-panel-state.png)
*Screenshot: Different machine states*

Current operating state of the controller:

**Idle:**
- Ready for commands
- No active job
- Green indicator typically

**Run:**
- Job executing
- G-code being processed
- Orange/blue indicator

**Hold:**
- Motion paused (feed hold)
- Position maintained
- Yellow indicator

**Alarm:**
- Machine locked
- Requires attention
- Red indicator
- Must unlock before operating

**Homing:**
- Homing cycle in progress
- Wait for completion

**Jog:**
- Manual jogging active
- Jog commands being processed

**Check:**
- G-code check mode
- Simulates without moving (if enabled)

**Door:**
- Safety door triggered (if equipped)
- Motion stopped
- Resume when door closed

![State Indicators](images/status-panel-state-colors.png)
*Screenshot: State colors and meanings*

## Feed Rate

### Current Feed Rate

Displays active feed rate in mm/min:
- Shows commanded feed rate from G-code
- Updates during job execution
- Zero when idle

**Example:**
```
F: 1500 mm/min
```

### Feed Rate Override

![Feed Rate Override](images/status-panel-feed-override.png)
*Screenshot: Feed rate override control*

Adjust speed during job execution:

**How to Use:**
1. Click on feed rate percentage
2. Enter new value (10% - 200%)
3. Press Enter
4. Adjustment applies immediately

**Use Cases:**
- **Slow down (50-90%)**: Difficult materials, detailed sections
- **Speed up (110-150%)**: Safe areas, rapids, roughing
- **Very slow (10-25%)**: Testing, first run, verification

**Default:** 100% (use commanded feed rate)

## Spindle Speed

### Current RPM

![Spindle Speed](images/status-panel-spindle.png)
*Screenshot: Spindle speed display*

Shows spindle/router speed:
- Displays commanded RPM from G-code (M3 S command)
- Only accurate if spindle controlled by controller
- Manual routers show command, not actual speed

**Example:**
```
S: 12000 RPM
```

### Spindle Override

Adjust spindle speed during operation:

**How to Use:**
1. Click on spindle RPM value
2. Enter new RPM value
3. Press Enter
4. Controller adjusts spindle (if supported)

**Requirements:**
- Controller must manage spindle
- Spindle must support speed control
- Manual routers cannot be controlled this way

**Use Cases:**
- Fine-tune cutting performance
- Adjust for material variations
- Compensate for tool wear

## Tool Number

![Tool Display](images/status-panel-tool.png)
*Screenshot: Current tool number*

Shows active tool number:
- Updates on tool change (M6 command)
- Matches tool shown in visualizer
- Important for multi-tool jobs

**Example:**
```
T1
```

### Changing Tool Number

Can manually update (advanced):
1. In visualizer, long-press tool indicator
2. Change tool number
3. Updates without triggering actual tool change

**When to use:**
- Manual tool change performed outside job
- Synchronizing with actual tool in spindle
- Testing tool change logic

## Buffer State

![Buffer State](images/status-panel-buffer.png)
*Screenshot: Buffer utilization indicator*

Shows controller's command buffer:
- How many commands queued
- Buffer utilization percentage
- Indicates communication health

**Normal:** Buffer stays partially filled (good)

**Buffer empty frequently:**
- Communication too slow
- Commands not streaming fast enough
- May cause stuttering motion

**Buffer always full:**
- Normal during active job
- Commands waiting to execute

## Additional Indicators

### Connection Status

Visual indicator of connection:
- **Green**: Connected and healthy
- **Yellow**: Connected but issues
- **Red**: Disconnected

![Connection Status](images/status-panel-connection.png)
*Screenshot: Connection status indicator*

### Homing Status

Badge or indicator showing:
- "Needs Homing" - Homing required
- "Homed" - Machine has been homed
- Important for operations requiring homing

### Alarm Indicator

When alarm active:
- Alarm code displayed (e.g., "Alarm:1")
- Description if available
- Red highlighting
- Unlock button available

![Alarm Display](images/status-panel-alarm.png)
*Screenshot: Alarm state with code*

## Real-Time Updates

The status panel updates in real-time:
- Position: Updates continuously during motion
- State: Changes immediately with state transitions
- Feed/Spindle: Updates as commanded
- Buffer: Reflects current queue state

**Update frequency:**
- Typically 5-10 Hz (5-10 times per second)
- Configurable in firmware
- Balance between accuracy and communication load

## Using Status Information

### Verifying Work Zero

After setting work zeros:
1. Check position in Status Panel
2. X, Y, Z should read close to 0.000
3. Jog slightly and verify values change correctly

### Monitoring Job Progress

During job:
- Watch Z position to see depth of cut
- Monitor feed rate to verify speed
- Check state stays "Run" (not "Hold" or "Alarm")

### Diagnosing Issues

**Machine not moving:**
- Check state (Alarm? Hold?)
- Check position (at soft limit?)
- Check feed rate (zero?)

**Unexpected position:**
- Compare work coords vs machine coords
- Verify correct workspace (G54-G59)
- Check for missed steps or mechanical issues

**Performance issues:**
- Monitor buffer utilization
- Low buffer = communication problem
- Check feed rate override (not too slow?)

## Coordinate Systems Explained

![Coordinate Systems](images/status-panel-coordinate-systems.png)
*Diagram: Work vs Machine coordinates*

### Machine Coordinates (MPos)

- Absolute position from home switches
- Set by homing cycle (typically 0,0,0 at home)
- Reference for entire machine
- Never changes unless you re-home

### Work Coordinates (WPos)

- Position relative to work zero
- Set by you for each job
- Different for each workspace (G54-G59)
- Formula: `WPos = MPos - Work Offset`

**Example:**
```
Machine Position (MPos): X=100, Y=150, Z=50
Work Offset (G54):       X=75,  Y=120, Z=55
Work Position (WPos):    X=25,  Y=30,  Z=-5
```

### Work Coordinate Offsets (WCO)

The offset between machine and work coordinates:
- Displayed as WCO in some interfaces
- Set when you zero axes
- Stored for each workspace

## Customization

Settings may allow customization:
- Units (mm vs inches) - currently mm only
- Update frequency
- Display precision (decimal places)
- Which coordinates to show

Check Settings > Application for options.

## Troubleshooting

### Position Not Updating

**Check:**
- Connection active
- Status reports enabled in firmware
- Not in alarm state
- Controller responding to commands

### Coordinates Don't Match Expectations

**Verify:**
- Correct workspace selected (G54-G59)
- Work offsets set correctly
- Haven't changed coordinate systems accidentally
- Machine homed correctly

### Feed/Spindle Shows Zero During Job

**Possible causes:**
- Job paused (Hold state)
- Feed rate override at very low value
- G-code doesn't include feed rate (F command)
- Communication delay

### Machine Coordinates Jump After Homing

**Normal behavior:**
- Homing resets machine coordinate system
- Work coordinates adjusted to maintain relationship
- Work offsets recalculated
- Toolpath position unchanged in visualizer

## Best Practices

### Regular Monitoring

During jobs:
- Glance at status periodically
- Watch for state changes
- Monitor position makes sense
- Check feed rate reasonable

### Before Starting Job

Verify status shows:
- State: Idle
- Connection: Green/Connected
- Position: Expected work coordinates
- Homing: Complete (if required)

### After Operations

Check status confirms:
- Job completed (state returned to Idle)
- Final position makes sense
- No alarms triggered
- Ready for next operation

## Related Topics

- [Control Panel](Control-Panel) - Setting work zeros
- [Jogging Controls](Jogging-Controls) - Manual positioning
- [3D Visualizer](3D-Visualizer) - Visual position feedback
- [Probing and Auto-Zero](Probing-and-Auto-Zero) - Setting work offsets
- [Console Panel](Console-Panel) - Raw status reports
