# Loading and Running G-code

This guide covers loading G-code files into ncSender and safely executing jobs on your CNC machine.

![Loading G-code Overview](images/loading-gcode-overview.png)
*Screenshot: G-code file loaded with toolpath preview*

## Before You Begin

### Prerequisites

- Machine is homed (if required by firmware)
- Work offsets are set (see [Probing and Auto-Zero](Probing-and-Auto-Zero))
- Correct workspace selected (G54-G59)
- Workpiece is secured
- Tools are installed and checked
- Spindle is ready

### G-code File Requirements

**Supported formats:**
- `.nc` - Standard G-code extension
- `.gcode` - Common G-code extension
- `.tap` - Tape format (also G-code)
- Plain text files containing G-code

**Units:**
- ncSender assumes **millimeters (G21)**
- Imperial (G20/inches) not yet supported
- Ensure your CAM outputs metric G-code

![G-code File Format](images/loading-gcode-format.png)
*Screenshot: Valid G-code file in text editor*

## Loading a G-code File

### Method 1: Load Button

1. Click **"Load G-code"** button in visualizer panel
2. File dialog opens
3. Browse to your G-code file
4. Select file and click Open
5. File uploads and parses
6. Toolpath appears in visualizer

![Load G-code Button](images/loading-gcode-button.png)
*Screenshot: Load G-code button location*

### Method 2: Drag and Drop (if supported)

Some versions may support drag-and-drop:
1. Drag file from file manager
2. Drop onto visualizer
3. File loads automatically

### Loading Progress

For large files:
- Progress indicator may appear
- Parsing takes a few seconds
- Visualizer renders when complete
- Be patient with very large files (100k+ lines)

![Loading Progress](images/loading-gcode-progress.png)
*Screenshot: File loading with progress indicator*

## Verifying the Toolpath

After loading, always verify the toolpath before running:

### Visual Inspection

![Toolpath Inspection](images/loading-gcode-inspection.png)
*Screenshot: Toolpath with annotations showing key areas to check*

**Check for:**
- ✅ Toolpath fits within work area
- ✅ Toolpath positioned correctly relative to work zero
- ✅ No unexpected rapids through material
- ✅ Z movements look correct (no crashes)
- ✅ All sections of job are present
- ✅ Tool changes in correct locations (if applicable)

### View Different Perspectives

Use view buttons to check from multiple angles:

1. **3D View**: Overall understanding
2. **Top View**: XY positioning and clearances
3. **Front View**: Z depths and heights
4. **Side View**: Another perspective on Z

![Different Views](images/loading-gcode-views.png)
*Screenshot: Same toolpath in different views*

### File Information

Review file details shown in visualizer:
- **Filename**: Correct file loaded?
- **Line count**: Expected number of lines?
- **Tools**: Correct tools listed?
- **Bounds**: Size looks reasonable?

## Pre-Run Checklist

Before clicking Run, verify:

### Machine State
- [ ] Machine is homed
- [ ] Status shows "Idle" (not Alarm)
- [ ] Connection is stable (green indicator)

### Work Setup
- [ ] Correct workspace selected (G54-G59)
- [ ] Work offsets set correctly (X, Y, Z zeros)
- [ ] Workpiece secured firmly
- [ ] No clamps in toolpath
- [ ] Work area is clear

![Work Setup Verification](images/loading-gcode-setup.png)
*Screenshot: Checking work coordinates and workspace*

### Tools
- [ ] Correct tool installed
- [ ] Tool properly tightened
- [ ] Tool matches G-code expectations
- [ ] Tool length verified (if using tool changes)

### Spindle/Router
- [ ] Spindle/router plugged in
- [ ] Speed set correctly
- [ ] Collet clean and tight
- [ ] RPM override at 100% (or desired value)

### Safety
- [ ] Safety glasses on
- [ ] Dust collection running
- [ ] Fire extinguisher accessible
- [ ] Phone nearby (emergency)
- [ ] Stop button location known
- [ ] You can stay present for entire job

## Running the Job

### Starting the Job

1. **Final check** of everything above
2. Click **"Run"** button in Control Panel
3. Job status changes to "Running"
4. Machine begins executing G-code

![Run Button](images/loading-gcode-run.png)
*Screenshot: Run button highlighted*

### What Happens

- G-code lines sent to controller sequentially
- Commands execute in order
- Position updates in real-time
- Completed lines gray out in visualizer
- Progress percentage updates
- Console shows each line sent

![Job Running](images/loading-gcode-running.png)
*Screenshot: Job in progress with progress indicator*

### During the Job

**Do:**
- ✅ Stay present and watch
- ✅ Listen for unusual sounds
- ✅ Watch for proper chip evacuation
- ✅ Keep hand near stop/pause button
- ✅ Monitor for any issues

**Don't:**
- ❌ Leave machine unattended
- ❌ Reach into work area
- ❌ Adjust clamps during cutting
- ❌ Change settings mid-job
- ❌ Disconnect or close application

## Pausing a Job

![Pause Button](images/loading-gcode-pause.png)
*Screenshot: Pause button during job*

### When to Pause

- Check work quality mid-job
- Clear chips
- Inspect tool condition
- Adjust vacuum hose
- Any concern about job progress

### How to Pause

1. Click **"Pause"** button
2. Machine decelerates and stops motion
3. Spindle continues running (usually)
4. Button changes to "Resume"

### While Paused

- Position is held
- Can check console for status
- Can clear chips safely
- **Do not** manually move machine
- **Do not** adjust work coordinates

### Resuming

1. Verify everything is okay
2. Clear work area
3. Click **"Resume"** button
4. Machine continues from paused position
5. Job proceeds normally

![Resume Button](images/loading-gcode-resume.png)
*Screenshot: Resume button while paused*

## Stopping a Job

![Stop Button](images/loading-gcode-stop.png)
*Screenshot: Stop button*

### When to Stop

- Something is wrong
- Emergency situation
- Job needs to be cancelled
- Setup was incorrect

### How to Stop

1. Click **"Stop"** button
2. Machine pauses briefly
3. Soft reset sent to controller
4. Job cannot be resumed (must restart from beginning)

### After Stopping

- Machine returns to Idle state
- Work coordinates preserved
- Can jog machine safely
- Must reload and restart job to continue

### Emergency Stop

For immediate emergencies:
1. Click **center jog button** (stop button)
2. Or press physical emergency stop on machine
3. Or power off controller/machine
4. Address emergency first
5. Assess machine and work afterward

## Job Completion

![Job Complete](images/loading-gcode-complete.png)
*Screenshot: Job completed successfully*

### When Job Finishes

- Status returns to "Idle"
- Progress shows 100%
- All toolpath lines grayed out
- Machine may move to end position
- Spindle may stop (depends on G-code)

### After Completion

1. **Stop spindle** (if still running)
2. **Raise Z axis** (jog up)
3. **Move to safe position**
4. **Inspect work**
5. **Remove workpiece** (when safe)
6. **Clean machine**

## Common Job Issues

### Job Starts in Wrong Position

**Cause:** Work offsets incorrect

**Solution:**
1. Stop job immediately
2. Verify work zeros (X, Y, Z)
3. Re-probe or manually set zeros
4. Reload job and restart

### Machine Alarms During Job

**Cause:** Various (soft limits, crash, probe fail, etc.)

**Solution:**
1. Note alarm code in console
2. Identify cause
3. Fix problem
4. Unlock machine
5. Assess damage
6. Restart job if safe

### Toolpath Doesn't Match Expectations

**Cause:** Wrong workspace, units, or offsets

**Solution:**
- Verify G54-G59 selection
- Check G20/G21 (inches/mm)
- Verify work coordinate values
- Reload G-code if needed

### Job Pauses Unexpectedly

**Cause:** Buffer issues, interference, or safety features

**Solution:**
- Check console for messages
- Look for interference (USB, Ethernet)
- Verify connection stability
- Resume when identified and resolved

## Advanced Features

### Feed Rate Override

During job:
1. Click feed rate percentage in Status Panel
2. Enter override value (10%-200%)
3. Press Enter
4. Machine adjusts speed in real-time

**Use cases:**
- Slow down for difficult sections
- Speed up for safe areas
- Testing cut quality

![Feed Rate Override](images/loading-gcode-feedrate.png)
*Screenshot: Adjusting feed rate override*

### Spindle Speed Override

During job:
1. Click spindle RPM in Status Panel
2. Enter new RPM value
3. Press Enter
4. Spindle adjusts speed (if controller supports)

**Note:** Only works if spindle is controller-managed (not manual router).

### Dry Run / Air Cut

Test job without cutting:
1. Raise Z offset (e.g., +10mm)
2. Run job in air
3. Verify movements
4. Lower Z offset back
5. Run actual job

**Or:**
- Some firmware supports feed rate override to very low values (10%)
- Allows watching entire job in slow motion
- Reset to 100% for actual cut

## Job Recovery

### Recovering from Stop

If you must stop mid-job:

**Cannot resume same job run:**
- ncSender/GrblHAL do not support resume after stop
- Must restart from beginning

**Workarounds:**
1. Edit G-code to start from specific line
2. Manually jog to position and run remaining code
3. Use CAM to generate "rest machining" toolpath
4. Prevention is best approach

### Starting from Specific Line

Advanced users can:
1. Note line number where stopped
2. Edit G-code file:
   - Remove completed lines
   - Add header with modal states (G90, G21, G54, etc.)
   - Set correct initial position
3. Save edited file
4. Load and run

**Warning:** Requires understanding of G-code. Errors can crash tool.

## G-code Best Practices

### G-code Header

Good G-code starts with initialization:
```gcode
G21         ; Millimeters
G90         ; Absolute positioning
G54         ; Work coordinate system
G17         ; XY plane
M3 S12000   ; Start spindle
G0 Z5       ; Safe Z height
```

### G-code Footer

Good G-code ends with cleanup:
```gcode
M5          ; Stop spindle
G0 Z50      ; Raise to safe height
G0 X0 Y0    ; Return to origin
M2          ; Program end
```

### Recommendations

- Always include units (G21)
- Always include positioning mode (G90)
- Always specify workspace (G54)
- Include safe Z moves between operations
- Add comments for readability
- Use consistent feed rates
- Test with air cuts first

## File Management

### Reloading Files

To reload same file after editing:
1. Click Load G-code
2. Select same file
3. File replaces current
4. Visualizer updates

### Multiple Files

To switch between files:
- Just load new file
- Previous file replaced
- No need to clear first

### File Organization

Keep your G-code organized:
- Descriptive filenames
- Version numbers if iterating
- Separate folder for each project
- Backup important files

## Related Topics

- [3D Visualizer](3D-Visualizer) - Understanding toolpath display
- [Control Panel](Control-Panel) - Job control buttons
- [Probing and Auto-Zero](Probing-and-Auto-Zero) - Setting work offsets
- [Console Panel](Console-Panel) - Monitoring job execution
- [Troubleshooting](Troubleshooting) - Common job issues
