# Button Interactions

ncSender uses different interaction patterns to provide both quick actions and safety confirmations. Understanding these patterns will help you use the application efficiently and safely.

## Interaction Types

### Click (Instant Action)
A quick click or tap triggers an immediate action.

**Examples:**
- Step buttons (0.1, 1, 10) in jogging controls
- Console clear button
- Theme toggle

### Long Press (Safety Confirmation)
Hold a button for a specified duration to trigger the action. A progress indicator shows the hold duration.

**Why long press?** This prevents accidental activation of critical functions like homing, zeroing axes, or tool changes.

### Dead-Man Switch
Some operations require continuous pressure to keep running. Release the button to stop.

**Example:** Continuous jogging (hold jog button for more than 300ms)

## Jogging Controls

### XY and Z Jog Buttons

**Quick Press (<300ms):**
- Jogs the selected distance in the chosen direction
- Uses the currently selected step size (0.1mm, 1mm, or 10mm)

**Long Press (>300ms):**
- Enters continuous jogging mode
- Machine moves continuously until you release the button
- Safety feature: automatically stops when released (dead-man switch)

**Center Button (Stop):**
- Click anytime to immediately stop all motion
- Works even when other controls are disabled
- Sends a real-time feed hold command

### Feed Rate Input
- Click the feed rate field to edit
- Enter custom values for jog speed (mm/min)
- Different defaults for each step size:
  - 0.1mm: 500 mm/min
  - 1mm: 3000 mm/min
  - 10mm: 8000 mm/min
- Z-axis automatically uses half the feed rate for safety

## Control Panel Buttons

### Home Button

**Long Press (1 second):**
- Triggers full machine homing sequence
- Progress bar shows hold duration
- Releases and blinks when complete

**Purpose:** Prevents accidental homing which could cause unexpected machine movement.

### Home Split Buttons (HX, HY, HZ)

**Long Press (1 second):**
- Homes individual axis
- Useful for selective homing
- Each button shows independent progress indicator

### Zero Axis Buttons

**Single Axis (X, Y, Z):**
- **Long Press (1 second)**: Sets work coordinate to zero for that axis
- Progress bar indicates hold duration

**Combined XY:**
- **Long Press (1 second)**: Sets both X and Y work coordinates to zero simultaneously
- Convenient for quickly zeroing horizontal plane

**Purpose:** Long press prevents accidentally zeroing axes, which would change your work coordinate system.

### Corner Position Buttons (↖, ↗, ↙, ↘)

**Long Press (1 second):**
- Moves to the saved corner position in work coordinates
- Moves to work coordinates (0,0) or (X max, Y max) based on corner
- Progress bar shows confirmation

**Purpose:** Provides quick access to material corners for alignment or tool changes.

### Park Position Button

**Single Click:**
- Moves to saved park position
- Uses machine coordinates for consistent parking

**Long Press (3 seconds):**
- **Saves** current position as new park position
- Progress bar fills during 3-second hold
- Blinks when position is saved
- Useful for setting a custom tool change position

**Purpose:** Different durations separate "go to park" from "save park position" to prevent accidents.

## 3D Visualizer

### Tool Change Indicator

**Long Press on Tool Number:**
- Manually change the active tool number
- Useful when using M6 tool change commands
- Progress indicator shows during hold
- Updates spindle visualization

**Purpose:** Prevents accidental tool number changes during job execution.

### View Controls

**Click View Buttons:**
- Instant switching between perspectives:
  - **3D**: Isometric 3D view
  - **Top**: Overhead orthographic
  - **Front**: Front-facing orthographic
  - **Side**: Side-facing orthographic

## Probing Dialog

### Start Probe Button

**Click:**
- Starts probing sequence immediately (if connection test passed)
- Button disabled until all required parameters are set
- If machine is in alarm state, button shows "Unlock" instead

### Connection Test Toggle

**Purpose:** When enabled, requires you to manually trigger the probe (touch probe to metal surface) before allowing the probing operation to start.

**How it works:**
1. Enable connection test toggle
2. Button stays disabled
3. Touch probe to metal surface to verify electrical connection
4. Light on probe should activate
5. Button becomes enabled after successful test

### Jog Controls in Probe Dialog

**Same behavior as main jog controls:**
- Short press: step movement
- Long press: continuous movement
- Disabled during active probing operation

## Status Panel

### Feed Rate Override

**Click Edit:**
- Click the feed rate percentage to edit
- Enter custom override (10%-200%)
- Press Enter or click away to apply

### Spindle Speed Override

**Click Edit:**
- Click the spindle RPM to edit
- Enter custom speed value
- Press Enter or click away to apply

## Job Control

### Run Button
**Click:** Starts job execution immediately

### Pause Button
**Click:** Pauses job execution (feed hold)

### Resume Button
**Click:** Resumes paused job

### Stop Button
**Click:** Safely stops job (brief pause before soft reset)

**Purpose:** Brief pause reduces chances of leaving marks on workpiece.

## General Tips

1. **Watch for Progress Indicators**: Any button with a long-press requirement shows a filling progress bar
2. **Border Blinking**: Indicates an action has completed (e.g., park position saved)
3. **Disabled State**: Grayed-out buttons cannot be activated (usually due to machine state)
4. **Hover for Details**: Many buttons show tooltips on hover
5. **Release Timing**: For long-press actions, you can release the button once the action triggers (you don't need to hold for the full duration)

## Safety Features

ncSender's button interactions are designed with safety in mind:

- **Long press for destructive actions**: Prevents accidental homing, zeroing, or tool changes
- **Dead-man switch for continuous jog**: Ensures machine stops if you release the button
- **Always-available stop button**: Center jog button works even when other controls are disabled
- **Connection test for probing**: Verifies probe is connected before starting potentially dangerous probing operations
- **Progress indicators**: Visual feedback ensures you know exactly what's happening

## Accessibility

- Touch-friendly: All interactions work with both mouse and touch input
- Visual feedback: Progress bars and color changes indicate state
- Clear labeling: Button purposes are clearly marked
- Consistent patterns: Similar actions use similar interaction patterns throughout the app
