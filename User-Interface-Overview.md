# User Interface Overview

This guide provides an overview of ncSender's main interface and how different panels work together.

![Main Interface](images/ui-overview-main.png)
*Screenshot: ncSender main interface with all panels labeled*

## Interface Layout

ncSender's interface is divided into three main areas:

1. **Top Toolbar** - Connection status, workspace selector, settings
2. **Left Panel** - 3D Visualizer with toolpath preview
3. **Right Panel** - Control panels (Status, Console, Jogging, etc.)

## Top Toolbar

![Top Toolbar](images/ui-overview-toolbar.png)
*Screenshot: Top toolbar with all elements*

The toolbar runs across the top and contains:

### Connection Indicator
- Shows current connection status
- Green: Connected
- Red: Disconnected
- Yellow: Connecting or issues

### Workspace Selector
- Dropdown showing current workspace (G54-G59)
- Click to switch between work coordinate systems
- Active workspace highlighted

### Machine State
- Displays current machine state (Idle, Run, Hold, Alarm)
- Color-coded for quick recognition
- Shows "Needs Homing" badge if required

### Alarm/Status Messages
- Shows alarm codes when triggered
- "Unlock" button appears during alarms
- Click to clear alarms (after addressing cause)

### Theme Toggle
- Sun/Moon icon for light/dark theme
- Instant theme switching
- Preference saved automatically

### Settings Button
- Gear icon opens settings dialog
- Access to all configuration options
- Firmware settings browser

![Toolbar States](images/ui-overview-toolbar-states.png)
*Screenshot: Toolbar showing different states*

## Left Panel - 3D Visualizer

![Left Panel](images/ui-overview-left-panel.png)
*Screenshot: Left panel with visualizer*

The left side displays the 3D toolpath visualizer:

### Main Components

**Load G-code Button:**
- Located at top of visualizer
- Click to load G-code files
- Supported formats: .nc, .gcode, .tap

**3D View Area:**
- Shows toolpath preview
- Interactive camera controls
- Real-time position during jobs

**View Controls:**
- Buttons for 3D, Top, Front, Side views
- Quick perspective switching
- Orthographic and isometric views

**File Information:**
- Filename display
- Line count
- Tool legend
- Job progress (during execution)

**Tool Legend:**
- Color-coded tools
- Shows all tools used in G-code
- Long-press to change active tool

### Visualizer Features

- Real-time tool position indicator
- Work grid showing coordinate system
- Completed lines gray out during jobs
- Progress percentage display
- Machine limits visualization

> See [3D Visualizer](3D-Visualizer) for complete details

## Right Panel - Control Tabs

![Right Panel](images/ui-overview-right-panel.png)
*Screenshot: Right panel with tabs*

The right panel contains multiple tabs for different functions:

### Panel Tabs

Located at top of right panel:
- **Status** - Machine position and state
- **Console** - Command history and manual input
- **Control** - Homing, zeros, job control
- **Jog** - Manual machine movement
- **Macros** - Custom command sequences (if available)

Click tabs to switch between panels.

### Status Tab

![Status Tab](images/ui-overview-status-tab.png)
*Screenshot: Status panel showing coordinates*

Displays:
- Work coordinates (X, Y, Z)
- Machine coordinates
- Machine state
- Feed rate and override
- Spindle speed
- Current tool number
- Buffer state

> See [Status Panel](Status-Panel) for details

### Console Tab

![Console Tab](images/ui-overview-console-tab.png)
*Screenshot: Console panel with command history*

Features:
- Scrolling command history
- Sent commands and responses
- Error and alarm messages
- Manual command input
- Clear button

> See [Console Panel](Console-Panel) for details

### Control Tab

![Control Tab](images/ui-overview-control-tab.png)
*Screenshot: Control panel with all buttons*

Includes:
- Home buttons (full and split)
- Work zero buttons (X, Y, Z, XY)
- Corner position buttons
- Park position
- Job control (Run, Pause, Stop)
- Probe button

> See [Control Panel](Control-Panel) for details

### Jog Tab

![Jog Tab](images/ui-overview-jog-tab.png)
*Screenshot: Jog panel with controls*

Contains:
- XY joystick pad (3x3 grid)
- Z axis controls
- Step size selector
- Feed rate input
- Center stop button

> See [Jogging Controls](Jogging-Controls) for details

### Macros Tab

![Macros Tab](images/ui-overview-macros-tab.png)
*Screenshot: Macros panel (if available)*

Provides:
- List of saved macros
- Execute button for each
- Create/edit functionality
- Custom command sequences

> See [Macros](Macros) for details

## Responsive Layout

The interface adapts to different window sizes:

### Full Size (Recommended)
- All panels visible
- Optimal workflow
- Best for desktop use

### Medium Size
- Panels stack or resize
- Still fully functional
- Good for laptop screens

### Small Size
- Some panels may hide
- Tab-based navigation more important
- Minimum size enforced

![Responsive Layouts](images/ui-overview-responsive.png)
*Screenshot: Interface at different sizes*

## Themes

ncSender supports light and dark themes:

### Light Theme
- Light background
- Dark text
- Better for bright environments
- Reduces eye strain in daylight

![Light Theme](images/ui-overview-light-theme.png)
*Screenshot: Light theme*

### Dark Theme
- Dark background
- Light text
- Better for dim environments
- Reduces glare at night
- Popular for CNC shops

![Dark Theme](images/ui-overview-dark-theme.png)
*Screenshot: Dark theme*

### Accent Colors
- Customize accent color in Settings
- Affects buttons, highlights, borders
- Gradient effects customizable
- Personal preference

## Workflow Integration

Understanding how panels work together:

### Typical Job Workflow

1. **Load G-code** (Left panel - Visualizer)
   - Click Load button
   - Select file
   - Verify toolpath

2. **Home Machine** (Right panel - Control tab)
   - Long-press Home button
   - Wait for completion

3. **Set Work Zeros** (Right panel - Control tab)
   - Jog to position (Jog tab)
   - Long-press zero buttons
   - Or use Probe button

4. **Verify Setup** (Right panel - Status tab)
   - Check coordinates
   - Verify machine state
   - Confirm workspace

5. **Run Job** (Right panel - Control tab)
   - Click Run button
   - Monitor in visualizer (Left panel)
   - Watch console for issues (Console tab)

6. **Monitor Progress** (All panels)
   - Visualizer shows progress
   - Status shows coordinates
   - Console shows commands
   - Control for Pause/Stop

### Panel Communication

All panels stay synchronized:
- Position updates across all views
- State changes reflected everywhere
- Commands sent from any panel appear in console
- Real-time coordination

![Workflow Diagram](images/ui-overview-workflow.png)
*Diagram: Information flow between panels*

## Keyboard Focus

Understanding focus and keyboard input:

**Console Input:**
- Click console input field
- Type commands
- Press Enter to send

**Jog Controls:**
- Click to focus
- Keyboard shortcuts (if enabled)
- Arrow keys for jogging

**Settings/Dialogs:**
- Tab to navigate fields
- Enter to confirm
- Esc to cancel

## Visual Feedback

The interface provides feedback through:

### Colors
- **Green**: Connected, success, active
- **Red**: Disconnected, alarm, error
- **Yellow/Orange**: Warning, hold, processing
- **Blue**: Information, running
- **Gray**: Disabled, inactive

### Progress Indicators
- Filling bars for long-press buttons
- Percentage for job progress
- Circular indicators for loading
- Buffer fill visualization

### Highlights
- Border changes on hover
- Active button highlighting
- Selected items emphasized
- Accent color for interaction

### Animations
- Smooth transitions
- Blinking for completed actions
- Pulsing for attention
- Rotating for loading

![Visual Feedback Examples](images/ui-overview-feedback.png)
*Screenshot: Various visual feedback states*

## Accessibility

Interface features for usability:

### Touch-Friendly
- Large touch targets
- Long-press gestures
- Swipe support (where applicable)
- Works on tablets

### Mouse-Friendly
- Hover states
- Right-click menus (where applicable)
- Scroll wheel support
- Drag and drop (where applicable)

### Clear Labels
- Descriptive button text
- Tooltips on hover
- Icons with meaning
- Consistent terminology

### High Contrast
- Readable text sizes
- Sufficient color contrast
- Theme options
- Clear visual hierarchy

## Customization

Personalizing your interface:

### In Settings
- Theme selection (light/dark)
- Accent colors
- Gradient colors
- Panel defaults
- Console behavior

### Panel Layout
- Resize panels (if supported)
- Show/hide elements
- Default tab selection
- Workflow preferences

> See [Settings and Configuration](Settings-and-Configuration) for details

## Performance

Interface optimization:

**Smooth Operation:**
- Hardware-accelerated graphics (visualizer)
- Efficient rendering
- Responsive controls
- Minimal lag

**Large Files:**
- Progressive loading
- Level-of-detail rendering
- Background processing
- Performance monitoring

**Long Jobs:**
- Memory management
- Console history limits
- Automatic cleanup
- Resource monitoring

## Tips for Efficient Use

### Learn Keyboard Shortcuts
- Faster workflow
- Less mouse movement
- Commonly used commands
- See [Keyboard Shortcuts](Keyboard-Shortcuts)

### Organize Workspace
- Position panels for your workflow
- Keep frequently used tabs visible
- Arrange windows on multi-monitor
- Create consistent layout

### Use Both Panels
- Visualizer for overview
- Control panels for precision
- Console for troubleshooting
- Status for monitoring

### Monitor Multiple Indicators
- Visualizer shows toolpath
- Status shows position
- Console shows communication
- Control shows state

## Common Interface Tasks

### Switching Workspaces
1. Click workspace dropdown in toolbar
2. Select G54-G59
3. Verify in visualizer

### Clearing Alarms
1. Note alarm code in toolbar/console
2. Identify and fix cause
3. Click Unlock button
4. Or send $X from console

### Loading New File
1. Click Load G-code
2. Select file
3. Wait for processing
4. Verify in visualizer

### Changing Themes
1. Click sun/moon icon in toolbar
2. Theme switches immediately
3. Preference saved

### Opening Settings
1. Click gear icon in toolbar
2. Navigate tabs
3. Change settings
4. Close when done

## Related Topics

- [3D Visualizer](3D-Visualizer) - Detailed visualizer guide
- [Status Panel](Status-Panel) - Status information
- [Console Panel](Console-Panel) - Command interface
- [Control Panel](Control-Panel) - Machine controls
- [Jogging Controls](Jogging-Controls) - Manual movement
- [Settings and Configuration](Settings-and-Configuration) - Customization
