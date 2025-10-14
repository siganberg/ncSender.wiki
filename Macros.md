# Macros

Macros allow you to create custom command sequences that can be executed with a single click, streamlining repetitive tasks.

![Macros Panel](images/macros-overview.png)
*Screenshot: Macros panel with saved macros*

> **Note:** Macro functionality may be in development or limited in current version. This guide covers expected/planned functionality.

## What Are Macros?

Macros are saved sequences of G-code or controller commands that automate common tasks:
- Tool change routines
- Work offset setting sequences
- Warm-up routines
- Custom probing sequences
- Machine setup commands
- Maintenance procedures

**Benefits:**
- Save time on repetitive tasks
- Ensure consistency
- Reduce errors
- Simplify complex operations
- Share procedures with others

## Creating Macros

### Basic Macro Creation

![Create Macro](images/macros-create.png)
*Screenshot: Macro creation dialog*

**Steps:**
1. Click "+" or "New Macro" button
2. Enter macro name
3. Add commands (one per line)
4. Optional: Add description
5. Save macro

**Example - Tool Change Macro:**
```
Name: Tool Change Position
Description: Move to safe tool change position

Commands:
G90           ; Absolute mode
G0 Z50        ; Raise Z to safe height
G0 X0 Y0      ; Move to front-left
M5            ; Stop spindle
```

### Macro Components

**Name:**
- Descriptive and unique
- Appears in macro list
- Easy to identify purpose

**Description (optional):**
- Explains what macro does
- Notes any requirements
- Usage instructions

**Commands:**
- G-code commands
- Controller commands ($, etc.)
- One command per line
- Comments allowed (with semicolons)

## Command Syntax

### Supported Commands

**G-code:**
```gcode
G0 X10 Y20        ; Rapid move
G1 X10 Y20 F1000  ; Linear move
G90               ; Absolute mode
G91               ; Incremental mode
```

**Controller Commands:**
```
$H                ; Home
$X                ; Unlock
?                 ; Status query
```

**Modal States:**
```gcode
G54               ; Work coordinate system
G21               ; Millimeters
G17               ; XY plane
```

### Comments

Add comments for clarity:
```gcode
; This is a comment
G0 Z10  ; Raise Z to clearance height
```

Comments help you remember:
- What each command does
- Why it's needed
- Any special requirements

### Variables (if supported)

Some implementations may support variables:
```
; Example (if supported)
#1 = 10          ; Set variable
G0 X#1           ; Use variable
```

Check documentation for availability.

## Running Macros

### Executing a Macro

![Run Macro](images/macros-run.png)
*Screenshot: Macro with run button*

**Method 1: From Macros Panel**
1. Open Macros tab in right panel
2. Find macro in list
3. Click "Run" or macro name
4. Commands execute sequentially

**Method 2: Keyboard Shortcut (if supported)**
- Assign shortcut to macro
- Press key combination
- Macro executes

### Execution Behavior

When you run a macro:
- Commands sent one at a time
- Wait for "ok" before next command
- Appears in Console panel
- Same as typing manually

**During Execution:**
- Monitor in Console
- Can pause/stop if needed
- Machine state must be appropriate
- Errors stop execution

### Macro Requirements

Before running:
- ✅ Machine connected
- ✅ Not in alarm state
- ✅ Appropriate machine state
- ✅ Understand what macro does
- ✅ Safe to execute commands

## Common Macro Examples

### Example 1: Safe Tool Change

```gcode
; Move to safe tool change position
G90           ; Absolute mode
G0 Z50        ; Raise Z to maximum safe height
G0 X0 Y0      ; Move to origin
M5            ; Stop spindle
; Wait for manual tool change, then resume
```

**When to use:** Any time you need to change tools

### Example 2: Machine Warm-Up

```gcode
; Warm up machine with small movements
G90           ; Absolute mode
G0 X10        ; Move X
G0 X0         ; Return X
G0 Y10        ; Move Y
G0 Y0         ; Return Y
G0 Z10        ; Move Z
G0 Z0         ; Return Z
; Repeat as needed
```

**When to use:** After powering on cold machine

### Example 3: Work Zero to Corner

```gcode
; Set work zero at current position
G10 L20 P1 X0 Y0 Z0  ; Set G54 to current position
```

**When to use:** After manually positioning tool

### Example 4: Return to Work Zero

```gcode
; Go back to work zero
G90           ; Absolute mode
G0 Z5         ; Raise Z to safe height
G0 X0 Y0      ; Go to XY zero
G0 Z0         ; Go to Z zero
```

**When to use:** Verify zero position, restart after interruption

### Example 5: Spindle Test

```gcode
; Test spindle at different speeds
M3 S6000      ; Start at 6000 RPM
G4 P5         ; Wait 5 seconds
M3 S12000     ; Increase to 12000 RPM
G4 P5         ; Wait 5 seconds
M3 S18000     ; Increase to 18000 RPM
G4 P5         ; Wait 5 seconds
M5            ; Stop spindle
```

**When to use:** Testing spindle, verifying control

### Example 6: Safe Park and Shutdown

```gcode
; Park machine and shutdown
M5            ; Stop spindle
G90           ; Absolute mode
G0 Z50        ; Raise Z
G53 G0 X0 Y0  ; Move to machine home position
M2            ; Program end
```

**When to use:** End of work day, before power off

## Managing Macros

### Editing Macros

![Edit Macro](images/macros-edit.png)
*Screenshot: Editing an existing macro*

1. Find macro in list
2. Click edit icon or right-click
3. Modify name, description, or commands
4. Save changes

**Editing tips:**
- Test changes with safe commands first
- Keep backup of working version
- Update description if behavior changes

### Deleting Macros

1. Find macro in list
2. Click delete icon
3. Confirm deletion

**Note:** Deletion is permanent

### Organizing Macros

**Categories (if supported):**
- Group by function
- Tool changes
- Setup routines
- Maintenance
- Testing

**Naming convention:**
```
[Category] - Action
Setup - Safe Tool Change
Maintenance - Spindle Test
Testing - Work Zero Verify
```

**Order:**
- Most used at top
- Alphabetical
- By workflow sequence

### Importing/Exporting

**Export Macros:**
- Backup your macros
- Share with others
- Transfer to another computer

**Import Macros:**
- Restore from backup
- Load shared macros
- Copy from another installation

![Import Export](images/macros-import-export.png)
*Screenshot: Import/Export buttons*

## Advanced Macro Features

### Conditional Logic (if supported)

Some systems support conditionals:
```gcode
; Example (if supported)
IF [#100 GT 0] THEN
  G0 X10
ENDIF
```

Check documentation for availability.

### Loops (if supported)

Repeat commands:
```gcode
; Example (if supported)
WHILE [#100 LT 10] DO
  G0 X#100
  #100 = [#100 + 1]
ENDWHILE
```

### Subroutines (if supported)

Call other macros or subroutines:
```gcode
; Example (if supported)
M98 P1000  ; Call subroutine 1000
```

### Pauses and User Input

Wait for user:
```gcode
M0            ; Pause for user action
; Or
M1            ; Optional pause
```

**Use cases:**
- Manual tool changes
- Workpiece flipping
- Verification steps

## Macro Safety

### Before Creating

**Considerations:**
- Commands are safe
- Order is correct
- No dangerous rapids
- Appropriate for machine
- Test individually first

### Testing Macros

**Recommended process:**
1. Create macro with safe commands
2. Run in air (Z raised)
3. Verify in Console
4. Test with slow feed override
5. Test full speed when confident

**Never:**
- ❌ Run untested macros on workpiece
- ❌ Assume commands will work
- ❌ Leave machine unattended
- ❌ Skip verification steps

### Emergency Stop

During macro execution:
- Click stop button
- Or use e-stop
- Macro execution halts
- May need to unlock

## Troubleshooting

### Macro Won't Run

**Check:**
- Machine connected
- Not in alarm state
- Macro syntax correct
- All commands valid

### Macro Stops Mid-Execution

**Causes:**
- Invalid command
- Machine limit reached
- Alarm triggered
- Communication error

**Solution:**
- Check Console for error
- Fix problematic command
- Restart from beginning

### Macro Does Unexpected Things

**Debug:**
- Run commands individually in Console
- Verify modal states (G90/G91, etc.)
- Check coordinate systems (G54, etc.)
- Add comments to understand flow

## Best Practices

### Creating Macros

1. **Start Simple:** Begin with few commands
2. **Test Incrementally:** Add commands one at a time
3. **Comment Liberally:** Explain each section
4. **Use Descriptive Names:** Clear and specific
5. **Document Requirements:** What must be true before running

### Using Macros

1. **Understand Before Running:** Know what it does
2. **Verify Conditions:** Check requirements met
3. **Monitor Execution:** Watch Console and machine
4. **Keep Backups:** Export regularly
5. **Share Wisely:** Only share tested macros

### Maintenance

- Review macros periodically
- Update for firmware changes
- Remove unused macros
- Keep descriptions current
- Test after updates

## Macro Library Ideas

Build a library of useful macros:

**Setup:**
- Tool change positions
- Work zero setting routines
- Homing sequences
- Probe routines

**Maintenance:**
- Spindle warm-up
- Axis testing
- Lubrication reminders
- Calibration checks

**Production:**
- Part-specific setups
- Multi-sided routines
- Batch processing
- Quality checks

**Safety:**
- Emergency park
- Safe shutdown
- Alarm recovery
- Limit testing

## Future Enhancements

Potential future macro features:
- Visual macro editor
- Macro recording (record actions)
- Macro library sharing
- Variables and expressions
- Conditional logic
- Error handling
- Macro debugging tools

## Related Topics

- [Console Panel](Console-Panel) - Manual command entry
- [Control Panel](Control-Panel) - Common operations
- [Button Interactions](Button-Interactions) - Quick actions
- [Troubleshooting](Troubleshooting) - Macro issues
