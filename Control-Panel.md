# Control Panel

The Control Panel provides access to essential machine control functions including homing, work offset management, job control, and workspace selection.

![Control Panel Overview](images/control-panel-overview.png)
*Screenshot: Main control panel showing all control sections*

## Overview

The Control Panel is located in the right-side panel and includes:
- **Home controls**: Full and single-axis homing
- **Work offset controls**: Set X, Y, Z zeros and corner positions
- **Park position**: Save and go to parking position
- **Job controls**: Run, pause, stop buttons
- **Workspace selector**: G54-G59 coordinate systems
- **Probe button**: Open probing dialog

## Homing Controls

![Homing Controls](images/control-panel-homing.png)
*Screenshot: Homing buttons with progress indicators*

### Full Home Button

**Location:** Top of control panel

**Function:** Homes all axes (X, Y, Z) sequentially

**How to Use:**
1. Long-press (1 second) the Home button
2. Progress bar fills during hold
3. Release when progress completes (or continue holding)
4. Machine executes homing cycle
5. Button blinks when homing complete

**Visual Feedback:**
- Progress indicator shows hold duration
- "Needs Homing" badge disappears when complete
- Button state indicates homing status

**When to Home:**
- First thing after powering on machine
- After any alarm or reset
- When "Needs Homing" indicator shows
- Before starting any job
- After manually moving machine while off

> **Note**: Homing requires limit switches. Long-press prevents accidental homing.

### Split Home Buttons (HX, HY, HZ)

![Split Home Buttons](images/control-panel-home-split.png)
*Screenshot: Individual axis homing buttons*

**Function:** Home individual axes independently

**How to Use:**
1. Long-press (1 second) desired axis button (HX, HY, or HZ)
2. Progress bar fills during hold
3. That axis homes while others stay in place
4. Useful for selective re-homing

**Use Cases:**
- Re-home single axis after issue
- Home Z before X/Y (safer for some machines)
- Troubleshooting limit switch issues
- Custom homing sequences

## Work Offset Controls (Zero Buttons)

![Work Offset Controls](images/control-panel-zero.png)
*Screenshot: Zero axis buttons with XY combined button*

Set work zero positions for current workspace (G54-G59).

### Single Axis Zero (X, Y, Z)

**Function:** Sets work coordinate to zero for one axis

**How to Use:**
1. Jog tool to desired zero position for that axis
2. Long-press (1 second) the axis zero button
3. Progress bar shows hold duration
4. Work coordinate for that axis set to 0.000

**Example - Setting Z Zero:**
1. Jog tool tip to top of workpiece
2. Long-press "Z" zero button
3. Z work coordinate now reads 0.000
4. Tool tip is at Z=0 in work coordinates

### Combined XY Zero

**Function:** Sets both X and Y work coordinates to zero simultaneously

**How to Use:**
1. Jog tool to desired XY zero position (e.g., corner of workpiece)
2. Long-press (1 second) the "XY" zero button
3. Both X and Y work coordinates set to 0.000

**Benefits:**
- Faster than setting X and Y individually
- Ensures both set at exact same time
- Convenient for corner positioning

### What is Work Zero?

![Work Zero Explanation](images/control-panel-work-zero-concept.png)
*Diagram: Work coordinates vs machine coordinates*

**Work Coordinates:**
- Position relative to your workpiece
- G-code programmed in work coordinates
- Different for each workspace (G54-G59)
- Independent of machine's physical position

**Machine Coordinates:**
- Absolute position from home switches
- Never changes
- Set by homing cycle
- Reference for all work coordinate systems

## Corner Position Buttons

![Corner Position Buttons](images/control-panel-corners.png)
*Screenshot: Four corner position buttons*

**Function:** Rapid movement to material corners

**Buttons:** ↖ (top-left), ↗ (top-right), ↙ (bottom-left), ↘ (bottom-right)

**How to Use:**
1. Long-press (1 second) desired corner button
2. Progress bar shows hold duration
3. Machine rapids to that corner in work coordinates

**Corner Positions:**
- **↖ Top-left:** X=0, Y=max
- **↗ Top-right:** X=max, Y=max
- **↙ Bottom-left:** X=0, Y=0
- **↘ Bottom-right:** X=max, Y=0

**Use Cases:**
- Quick material alignment verification
- Return to corner after tool change
- Verify work zero accuracy
- Position for edge finding

> **Note**: Corners are based on configured machine dimensions in Settings.

## Park Position

![Park Position Button](images/control-panel-park.png)
*Screenshot: Park button with save function*

**Function:** Save and go to a parking position (usually for tool changes)

### Go to Park (Single Click)

1. Click park button (quick press)
2. Machine rapids to saved park position
3. Uses machine coordinates (absolute position)

### Save Park Position (Long Press - 3 seconds)

1. Jog machine to desired park location
2. Long-press park button for 3 seconds
3. Progress bar fills slowly
4. Button blinks when position saved
5. This position now saved for future use

**Typical Park Positions:**
- Front-left corner for easy access
- Raised Z for clearance
- Away from workpiece
- Comfortable for tool changes

**Benefits:**
- Consistent tool change location
- Machine coordinates (works across all workspaces)
- Safe position away from workpiece
- Quick return to work after tool change

## Job Control

![Job Control Buttons](images/control-panel-job.png)
*Screenshot: Run, pause, and stop buttons*

### Run Button

**Function:** Starts execution of loaded G-code

**How to Use:**
1. Load G-code file
2. Verify toolpath in visualizer
3. Ensure machine homed and work zeros set
4. Click "Run" button
5. Job begins executing

**State Changes:**
- Button becomes "Pause" during job
- Status shows "Running"
- Progress percentage displays
- Completed lines gray out in visualizer

### Pause Button

**Function:** Pauses job execution (feed hold)

**How to Use:**
1. Click "Pause" during job
2. Machine decelerates and holds position
3. Spindle continues running
4. Button changes to "Resume"

**When to Pause:**
- Check workpiece condition
- Adjust clamps
- Clear chips
- Verify tool condition

### Resume Button

**Function:** Resumes paused job

**How to Use:**
1. Click "Resume" after pause
2. Machine continues from paused position
3. Button changes back to "Pause"

### Stop Button

**Function:** Safely stops running job

**How to Use:**
1. Click "Stop" during job or pause
2. Machine pauses briefly
3. Soft reset sent to controller
4. Job cannot be resumed (must restart from beginning)

**Safety Feature:**
- Brief pause before reset reduces workpiece marks
- Smoother than immediate stop
- Still very fast (< 1 second)

## Workspace Selector

![Workspace Selector](images/control-panel-workspace.png)
*Screenshot: Workspace dropdown showing G54-G59*

**Function:** Switch between work coordinate systems

**Available Workspaces:**
- G54 through G59 (6 total)
- Each has independent X, Y, Z zeros
- Common to use G54 for primary work

**How to Use:**
1. Click workspace dropdown
2. Select desired workspace (G54-G59)
3. Active workspace shown in selector
4. Toolpath visualizer updates to show position relative to selected workspace

**Use Cases:**
- Multiple workpieces on same table
- Different origins for different operations
- Separate setups on fixturing
- Multi-sided operations

**Workflow:**
1. Select workspace (e.g., G54)
2. Set work zeros for that workspace
3. Run job using that workspace
4. Switch to different workspace (e.g., G55)
5. Set different work zeros
6. Each workspace independent

![Multiple Workspaces](images/control-panel-multiple-workspaces.png)
*Diagram: Multiple work coordinate systems on one machine*

## Probe Button

**Function:** Opens probing dialog

**How to Use:**
1. Click "Probe" button
2. Probe dialog opens
3. Configure probe settings
4. Execute probing operation
5. Work zeros set automatically

**See Also:** [Probing and Auto-Zero](Probing-and-Auto-Zero) for complete probing guide

## Status Indicators

![Status Indicators](images/control-panel-status.png)
*Screenshot: Various status indicators*

### Connection Status

- **Connected**: Green indicator
- **Disconnected**: Red indicator
- **Connecting**: Yellow/orange

### Machine State

- **Idle**: Ready for commands
- **Run**: Executing job
- **Hold**: Paused/feed hold
- **Alarm**: Machine locked
- **Homing**: Homing in progress

### Needs Homing

- Badge appears when homing required
- Disappears after successful home
- Some operations disabled until homed

## Button Interaction Summary

![Button Interaction Guide](images/control-panel-interactions.png)
*Screenshot: Different button press durations*

**Click (Instant):**
- Run, Pause, Resume, Stop
- Go to Park
- Workspace selector
- Probe button

**Long Press (1 second):**
- Home (full)
- Home split (HX, HY, HZ)
- Zero axis (X, Y, Z, XY)
- Corner positions (↖, ↗, ↙, ↘)

**Long Press (3 seconds):**
- Save park position

> **See Also:** [Button Interactions](Button-Interactions) for detailed interaction guide

## Integration with Other Panels

The Control Panel works with:
- **[Status Panel](Status-Panel)**: Shows current positions and machine state
- **[3D Visualizer](3D-Visualizer)**: Visualizes work zero positions and job progress
- **[Console Panel](Console-Panel)**: Displays commands sent from control buttons
- **[Jogging Controls](Jogging-Controls)**: Manual positioning before using zero buttons

## Best Practices

### Before Starting a Job

1. ✅ Home the machine
2. ✅ Load G-code file
3. ✅ Select correct workspace (G54-G59)
4. ✅ Set work zeros (manual or probing)
5. ✅ Verify toolpath in visualizer
6. ✅ Check spindle speed and feed rate
7. ✅ Clear work area
8. ✅ Have stop button ready

### Work Zero Workflow

1. Jog to position using [Jogging Controls](Jogging-Controls)
2. Or use [Probing](Probing-and-Auto-Zero) for accurate positioning
3. Set work zeros with zero buttons
4. Verify in Status Panel that zeros are correct
5. Consider dry run with Z raised

### Workspace Management

**Simple Projects:**
- Use G54 for everything
- Re-zero as needed

**Multiple Workpieces:**
- G54 for first workpiece
- G55 for second workpiece
- G56 for third, etc.
- Switch workspace, don't re-zero G54

**Multi-Sided Work:**
- G54 for side 1
- G55 for side 2 after flip
- Each side has own reference

## Troubleshooting

### Buttons Disabled/Grayed Out

**Causes:**
- Machine in alarm state (unlock first)
- Not connected to controller
- Homing required but not complete
- Job running (some buttons)

**Solution:**
- Check machine state in status area
- Unlock if alarmed
- Complete homing if required
- Stop job if needed

### Zero Button Doesn't Work

**Check:**
- Holding for full 1 second
- Machine not in alarm
- Connected to controller
- Watching for progress bar

### Home Button Doesn't Trigger

**Check:**
- Holding for full 1 second
- Limit switches connected
- Firmware homing enabled ($22=1)
- No alarm state

### Park Button Goes to Wrong Position

**Causes:**
- Park position not saved yet
- Wrong position was saved
- Machine coordinates changed (shouldn't happen)

**Solution:**
- Re-save park position (3 second hold)
- Jog to correct position first
- Test with single click

### Work Zero in Wrong Place

**Check:**
- Correct workspace selected (G54-G59)
- Didn't accidentally zero wrong axis
- Tool in correct position when zeroed
- No machine drift since zeroing

**Solution:**
- Re-zero affected axes
- Use probing for accuracy
- Verify in Status Panel

## Related Topics

- [Button Interactions](Button-Interactions) - Detailed interaction patterns
- [Jogging Controls](Jogging-Controls) - Manual positioning
- [Probing and Auto-Zero](Probing-and-Auto-Zero) - Automatic work zero setting
- [Status Panel](Status-Panel) - Viewing current positions
- [3D Visualizer](3D-Visualizer) - Visual feedback of positions
