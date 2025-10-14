# Probing and Auto-Zero

The probing feature in ncSender allows you to accurately set work coordinates using touch probes. This is essential for ensuring your toolpaths run at the correct position relative to your workpiece.

## Overview

ncSender supports three types of probes:
- **3D Probe**: Ball-point probe for multi-axis probing
- **Standard Block**: Fixed-dimension probe block (most common)
- **AutoZero Touch**: Sienci AutoZero Touch plate

## Opening the Probe Dialog

1. Click the **"Probe"** button in the Control Panel
2. The probe dialog opens with visualizer and controls
3. Configure probe type and parameters
4. Select probing axis
5. Start the probing operation

## Probe Types

### 3D Probe

Ball-point touch probe for multi-directional sensing.

**Configurable Parameters:**
- **Diameter**: Ball point diameter (mm)
- **Z-Plunge**: How far to plunge during probing (1-5mm)
- **Z-Offset**: Fine-tune Z-zero position (-0.5 to 0.5mm)
- **Rapid Movement**: Speed for non-probing moves (1000-5000 mm/min)

**Available Probing Axes:**
- Z: Probe top surface only
- XYZ: Probe corner (X, Y, and Z)
- XY: Probe corner (X and Y only, no Z)
- X: Probe single X edge
- Y: Probe single Y edge
- Center - Inner: Find center of internal feature
- Center - Outer: Find center of external feature

**Center Probing:**
- Enter X and Y dimensions of feature
- Machine probes multiple sides to calculate center
- Sets work zero at calculated center point

### Standard Block

Fixed probe block, the most common type.

**Configurable Parameters:**
- **Z Thickness**: Height of probe block (mm)
- **XY Thickness**: Width of probe block edges (mm)
- **Z Probe Distance**: How far down to probe for Z (1-30mm)
- **Rapid Movement**: Speed for non-probing moves (1000-5000 mm/min)

**Available Probing Axes:**
- Z: Probe top surface
- XYZ: Probe corner (X, Y, and Z)
- XY: Probe corner (X and Y only)
- X: Probe single X edge
- Y: Probe single Y edge

**How It Works:**
- Place block on workpiece surface or at edge
- Select probing axis and corner/side
- ncSender calculates work zero based on block dimensions

### AutoZero Touch

Sienci AutoZero Touch plate for corner probing.

**Configurable Parameters:**
- **Bit Diameter**: Select tool diameter or use Auto/Tip
  - **Auto**: Detects bit diameter automatically
  - **Tip**: Uses tool tip (pointed tools)
  - **Custom**: Enter specific diameter

**Available Probing Axes:**
- Z: Probe top surface
- XYZ: Probe corner
- XY: Probe X and Y edges
- X: Probe X edge only
- Y: Probe Y edge only

## Probing Procedures

### Z-Only Probing

Sets work zero for Z-axis (top of workpiece).

**Steps:**
1. Select probe type
2. Set probing axis to **Z**
3. Position probe:
   - Place probe block on workpiece surface
   - OR position ball probe above surface
4. Jog tool tip to approximately 5-10mm above probe
5. Click **"Start Probe"**
6. Machine probes downward until contact
7. Work Z zero is set to probe top surface (accounting for probe thickness)

### XY Corner Probing

Sets work zero for X and Y at a corner.

**Steps:**
1. Select probe type
2. Set probing axis to **XY** or **XYZ**
3. **Select corner** in visualizer:
   - Click one of the four corners: ↖, ↗, ↙, ↘
   - Selected corner highlights in visualizer
4. Position probe at chosen corner
5. Jog tool to approximately 10mm away from probe in both X and Y
6. Click **"Start Probe"**
7. Machine probes both edges sequentially
8. Work zero set at corner (accounting for probe dimensions and tool diameter)

**Corner Selection:**
- ↖ Top-left: Probes right and bottom edges
- ↗ Top-right: Probes left and bottom edges
- ↙ Bottom-left: Probes right and top edges
- ↘ Bottom-right: Probes left and top edges

### XYZ Corner Probing

Sets work zero for all three axes at a corner.

**Steps:**
1. Select probe type
2. Set probing axis to **XYZ**
3. Select corner in visualizer
4. Position probe at corner
5. Jog tool above and away from probe (10mm clearance)
6. Click **"Start Probe"**
7. Machine probes Z first, then X and Y edges
8. All three work zeros set at corner position

**3D Probe Option - Probe Z First:**
- Toggle to probe Z before or after X/Y
- Some workflows prefer setting Z last for better accuracy

### Single Axis Probing (X or Y)

Sets work zero for a single edge.

**Steps:**
1. Select probe type
2. Set probing axis to **X** or **Y**
3. **Select side** in visualizer:
   - For X: Left or Right
   - For Y: Front or Back
4. Position probe at selected edge
5. Jog tool approximately 10mm away from probe
6. Click **"Start Probe"**
7. Machine probes the edge
8. Work zero set at edge position

**Side Selection (X-axis):**
- **Left**: Probes from right side, sets X=0 at left edge
- **Right**: Probes from left side, sets X=0 at right edge

**Side Selection (Y-axis):**
- **Front**: Probes from back, sets Y=0 at front edge
- **Back**: Probes from front, sets Y=0 at back edge

### Center Finding (3D Probe Only)

Finds center of internal or external features.

**Center - Inner (Hole/Pocket):**
1. Enter X and Y dimensions of feature
2. Position probe approximately at center
3. Machine probes all four sides
4. Calculates and sets center as work zero

**Center - Outer (Boss/Block):**
1. Enter X and Y dimensions of feature
2. Position probe near feature
3. Optionally enable "Probe Z First"
4. Machine probes all four sides
5. Calculates and sets center as work zero

## Connection Test

Verifies probe electrical connection before probing.

**How to Use:**
1. Enable **"Connection Test"** toggle
2. Touch probe to metal surface
3. Verify probe light activates
4. "Start Probe" button becomes enabled
5. Now safe to start probing operation

**Purpose:**
- Confirms probe circuit is working
- Prevents crashes from disconnected probes
- Recommended for first-time setup

**When to Use:**
- First time using a probe
- After changing probe connections
- When troubleshooting probe issues
- Any time you want extra confirmation

## Probing Safety

### Before Probing

- **Verify Connection**: Use connection test feature
- **Check Clearances**: Ensure tool has room to move
- **Slow Approach**: Jog tool close but not touching
- **Correct Probe Type**: Select matching probe type in settings
- **Verify Dimensions**: Double-check probe block measurements

### During Probing

- **Watch Closely**: Never leave machine unattended during probing
- **Stop Button Ready**: Keep finger near center stop button
- **Monitor Movement**: Verify machine moves in expected directions
- **Listen**: Unusual sounds may indicate problems

### After Probing

- **Remove Probe**: Take probe away from work area
- **Verify Zero**: Check work coordinate readout makes sense
- **Test Move**: Jog tool to verify zero position is correct
- **Run Air Job**: Consider dry run before actual cutting

## Probe Settings

### Saving Settings

All probe settings are automatically saved when changed:
- Probe type selection
- Probe dimensions and parameters
- Probing axis preference
- Connection test requirement
- Selected bit diameters (AutoZero Touch)

Settings persist across sessions and are restored when dialog reopens.

### Parameter Validation

ncSender validates probe parameters:
- **Red border**: Invalid value
- **Error message**: Explains what's wrong
- **Disabled button**: Can't start probing with invalid parameters

**Common Validations:**
- Probe diameter must be positive
- Z-plunge must be 1-5mm
- Dimensions must be reasonable (10-1000mm)
- Rapid movement within safe range

## Visual Guide

### Probe Visualizer

The right side of the probe dialog shows:
- 3D model of selected probe type
- Current probing axis configuration
- Corner/side selection indicators (where applicable)
- Tool position indicator

**Interactive Elements:**
- **Click corners** to select for XYZ/XY probing
- **Click sides** to select for X/Y probing
- **Visual feedback** shows your selection

### Progress Indicators

During probing:
- Status messages appear in console
- Machine position updates in real-time
- 3D visualizer shows tool movement
- Completion message confirms success

## Troubleshooting

### Probe Doesn't Trigger

**Check:**
- Probe is plugged in correctly
- Connection test passes
- Probe light activates when touched to metal
- Tool is conductive (grounded)
- Controller probe input is configured

### Probe Triggers Too Early

**Check:**
- Electrical interference (unplug nearby devices)
- Probe cable shielding
- Controller probe input sensitivity
- Damaged probe

### Incorrect Work Zero Position

**Check:**
- Correct probe type selected
- Probe dimensions entered correctly
- Correct corner/side selected
- Tool diameter entered (for XY probing)

### Probing Crashes

**Immediate Actions:**
1. Hit center stop button
2. Unlock machine if in alarm
3. Inspect for damage

**Prevention:**
- Use connection test
- Verify clearances before starting
- Start with Z probing only to test
- Slow down rapid movement speed

### Start Probe Button Disabled

**Reasons:**
- Connection test enabled but not passed
- Invalid parameters (check for red borders)
- No corner/side selected (for XY/X/Y probing)
- Machine in alarm state

## Integration with Workflow

### Typical Workflow

1. **Mount workpiece** and secure probe
2. **Home machine** (if required)
3. **Load G-code** to see toolpath
4. **Open probe dialog**
5. **Configure probe** type and parameters
6. **Jog to position** tool near probe
7. **Run connection test** (recommended)
8. **Start probing** operation
9. **Remove probe** from work area
10. **Verify zero** position
11. **Run job**

### Multiple Work Offsets

ncSender supports G54-G59 work coordinate systems:
- Probe different positions for different workpieces
- Switch between work offsets without re-probing
- Each offset stores independent X, Y, Z zeros

### Re-Probing

**When to re-probe:**
- Tool change (especially Z-axis)
- Workpiece repositioned
- Switching to different feature
- After alarm/reset
- Suspected incorrect zero

## Advanced Techniques

### Probe Offset Compensation

**Z-Offset Field** (3D Probe):
- Fine-tune Z-zero position
- Compensate for probe wear
- Adjust for different material compression
- Range: -0.5mm to +0.5mm

### Custom Bit Diameters

**AutoZero Touch Only:**
- Click "Bit Diameter" dropdown
- Enter custom diameter
- Click +Add to save for future use
- Remove unwanted diameters with × button

### Rapid Movement Speed

Adjust for your comfort level:
- **Slower** (1000-2000 mm/min): More cautious, first-time use
- **Faster** (3000-5000 mm/min): Experienced users, faster workflow
- Doesn't affect probing speed (controlled by firmware)

## Related Topics

- [Jogging Controls](Jogging-Controls) - Manual positioning before probing
- [Control Panel](Control-Panel) - Setting work zeros manually
- [Status Panel](Status-Panel) - Viewing work coordinates
- [Button Interactions](Button-Interactions) - Long-press behaviors in probe dialog
