# ncSender Plugin Development Guide

Complete and up-to-date guide for developing plugins for ncSender CNC controller software.

---

## Table of Contents

- [Overview](#overview)
- [Plugin Structure](#plugin-structure)
- [Manifest Fields](#manifest-fields)
- [Plugin Lifecycle](#plugin-lifecycle)
- [Context API](#context-api)
- [Command Processing](#command-processing)
- [Event System](#event-system)
- [Settings Management](#settings-management)
- [Plugin Messages (MSG Protocol)](#plugin-messages-msg-protocol)
- [UI Integration](#ui-integration)
- [Real-Time Data Access](#real-time-data-access)
- [Distribution](#distribution)
- [Examples](#examples)
- [Best Practices](#best-practices)

---

## Overview

### What is a Plugin?

An ncSender plugin is a JavaScript module that extends the CNC controller software. Plugins can:

- **Intercept and modify commands** before they're sent to the controller
- **Inject additional commands** into the command stream
- **React to events** like job start, job end, and controller messages
- **Provide configuration UIs** for user settings
- **Add custom tools** to the Tools menu
- **Display interactive dialogs** to users
- **Access real-time machine state** and controller data

### Plugin Categories

Plugins are organized by category:

**Exclusive Categories** (only one enabled at a time):
- `tool-changer` - Tool changer workflows (priority 50-100)

**Non-Exclusive Categories** (multiple can be enabled):
- `post-processor` - G-code file transformation (priority 120-150, runs first)
- `utility` - General utilities (priority 0-50)
- `gcode-generator` - G-code generation tools (priority 0-50)
- `custom` - Custom tools and extensions (priority varies)

**Exclusive Categories**: Categories like `tool-changer` only allow one plugin to be enabled at a time. When you enable a plugin in an exclusive category, other plugins in that category are automatically disabled.

**Post-Processor Plugins**: Special category for transforming loaded G-code files. These plugins use the `onGcodeProgramLoad` event to modify entire files when they are loaded or uploaded. Common uses include converting CAM output to machine-specific format, adjusting feed rates, transforming tool changes, and adding safety sequences.

### Installation Locations

Plugins are installed in platform-specific directories:

- **macOS**: `~/Library/Application Support/ncSender/plugins/`
- **Linux**: `~/.config/ncSender/plugins/`
- **Windows**: `%APPDATA%\ncSender\plugins\`

**Plugin settings** are stored separately in `plugin-config/` to prevent data loss during reinstallation.

---

## Plugin Structure

### Minimum Required Files

```
plugins/com.yourname.pluginname/
├── manifest.json    # Plugin metadata (required)
└── index.js         # Plugin code (required)
```

### Optional Files

```
plugins/com.yourname.pluginname/
├── manifest.json
├── index.js
├── icon.png         # Plugin icon
└── README.md        # Documentation
```

### manifest.json

Every plugin requires a `manifest.json` file with the following structure:

```json
{
  "id": "com.yourname.pluginname",
  "name": "Plugin Name",
  "version": "1.0.0",
  "minAppVersion": "0.3.11",
  "entry": "index.js",
  "author": "Your Name",
  "description": "Brief description of plugin functionality",
  "category": "utility",
  "priority": 50,
  "icon": "icon.png",
  "events": [
    "onBeforeCommand",
    "onAfterJobEnd",
    "message"
  ],
  "permissions": ["gcode.modify"]
}
```

### index.js

**IMPORTANT:** The entry point file must use ES6 module syntax with `export function`, NOT `module.exports`.

```javascript
/**
 * Called when the plugin loads
 * @param {Object} ctx - Plugin context object
 */
export function onLoad(ctx) {
  ctx.log('Plugin loaded');

  // Register event handlers
  ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
    // Modify commands
    return commands;
  });

  // Register tool menu items
  ctx.registerToolMenu('My Tool', async () => {
    ctx.showDialog('My Tool', '<p>Hello!</p>');
  });
}

/**
 * Called when the plugin unloads
 */
export function onUnload() {
  console.log('Plugin unloaded');
  // Clean up resources
}
```

**Common Mistakes:**

❌ **WRONG** - Using CommonJS syntax:
```javascript
function onLoad(ctx) { ... }
module.exports = { onLoad };
```

✅ **CORRECT** - Using ES6 export syntax:
```javascript
export function onLoad(ctx) { ... }
export function onUnload() { ... }
```

---

## Manifest Fields

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier (reverse domain notation: `com.yourname.pluginname`) |
| `name` | string | Display name shown in UI |
| `version` | string | Semantic version (e.g., "1.0.0") |
| `entry` | string | Entry point JavaScript file (typically "index.js") |
| `category` | string | Plugin category: `post-processor`, `tool-changer`, `utility`, `gcode-generator`, `custom` |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `minAppVersion` | string | Minimum ncSender version required (e.g., "0.3.11") |
| `author` | string | Plugin author name |
| `description` | string | Brief description of functionality |
| `priority` | number | Execution priority (higher executes first, default: 0) |
| `icon` | string | Path to icon file (PNG or SVG) relative to plugin directory |
| `events` | array | List of events this plugin handles |
| `permissions` | array | Required permissions (e.g., "gcode.modify") |

### Priority and Execution Order

Plugins with **higher priority values execute first**:

- **Priority 150**: Post-processors (executes first - transforms entire file)
- **Priority 120**: Post-processors (executes second)
- **Priority 100**: Utility plugins
- **Priority 50**: Tool changer plugins
- **Priority 0 or undefined**: Executes last

**Priority Ranges by Category**:
- `post-processor`: 120-150 (file-level transformations)
- `tool-changer`: 50-100 (tool change automation)
- `utility`: 0-50 (general utilities)
- `gcode-generator`: 0-50 (code generation)

**Example use case**: A CAM post-processor with `priority: 130` transforms the loaded file first, then an AutoDustBoot plugin with `priority: 100` injects commands during execution, followed by a tool changer plugin with `priority: 50`.

---

## Plugin Lifecycle

### Loading

1. ncSender reads enabled plugins from the registry (`plugins.json`)
2. Loads each plugin's `manifest.json`
3. Validates required fields
4. Imports the plugin module (`index.js`)
5. Creates a plugin context with API access
6. Calls `onLoad(ctx)` with the context

### Unloading

1. Calls `onUnload()` if defined
2. Unregisters all event handlers
3. Removes tool menu items
4. Removes configuration UI
5. Clears plugin from memory

### Reloading

During development, you can reload a plugin without restarting ncSender:

1. Plugin is unloaded (cleanup)
2. Module is re-imported with cache-busting timestamp
3. Plugin is loaded again with fresh code

---

## Context API

The `ctx` object passed to `onLoad()` provides all plugin functionality.

### Properties

```javascript
ctx.pluginId        // string: Your plugin's ID
ctx.manifest        // object: Your plugin's manifest.json data
```

### Logging

```javascript
ctx.log(...args)
// Logs with [PLUGIN:pluginId] prefix
// Example: ctx.log('Processing command', { tool: 1 });
// Output: [2025-01-15T10:30:00.000Z] [PLUGIN:com.example.plugin] Processing command { tool: 1 }
```

### Settings

```javascript
// Get plugin settings (returns {} if not set)
const settings = ctx.getSettings();

// Save plugin settings (merged with existing)
ctx.setSettings({ enabled: true, threshold: 100 });

// Get application settings
const appSettings = ctx.getAppSettings();
const unitsPreference = appSettings.unitsPreference; // 'metric' or 'imperial'
```

### Machine State

```javascript
// Get current machine state
const state = ctx.getMachineState();
if (state) {
  const { x, y, z } = state.machineCoordinates;
  const controllerState = state.controllerState; // 'Idle', 'Run', 'Hold', 'Alarm'
}
```

### Broadcasting Events

```javascript
// Broadcast custom event to all connected clients
ctx.broadcast('plugin:custom-event', { status: 'processing', progress: 50 });

// Emit event with plugin ID prefix
ctx.emitToClient('status-update', { percent: 75 });
// Clients receive: 'plugin:com.example.plugin:status-update'
```

### Event Registration

```javascript
// Register event handler
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // Handle event
  return commands;
});

// Register WebSocket event handler
ctx.onWebSocketEvent('cnc-data', (data) => {
  ctx.log('Received from controller:', data);
});
```

### UI Methods

```javascript
// Show dialog to users
ctx.showDialog(title, htmlContent, options);

// Register tool menu item
ctx.registerToolMenu(label, callback, options);

// Register configuration UI
ctx.registerConfigUI(htmlContent);
```

### Utilities

```javascript
// Parse M6 tool change commands
const parsed = ctx.utils.parseM6Command('M6 T1');
// Returns: { matched: true, toolNumber: 1, originalCommand: 'M6 T1' }
```

---

## Command Processing

### How Command Processing Works

Plugins do NOT send commands directly. Instead, they **intercept, modify, insert, and append** commands in the command stream.

When a command is sent to the controller:

1. Command is formatted as a command array with metadata
2. Plugins are sorted by priority (highest first)
3. Each plugin's `onBeforeCommand` handler receives the command array
4. Plugin can:
   - **Modify** existing commands
   - **Insert** commands before/after the original
   - **Append** new commands to the array
   - **Mark commands as silent** to hide from terminal
5. Modified array is passed to the next plugin
6. Final array is sent to the controller

### Command Array Structure

Commands are passed as an array of command objects:

```javascript
[
  {
    command: "G0 X10 Y20",        // The G-code command string
    isOriginal: true,              // True for the original command
    displayCommand: null,          // Optional display name for UI
    meta: {                        // Command metadata
      silent: false,               // Hide from terminal if true
      source: 'client'             // 'client', 'job', 'macro', 'plugin'
    },
    commandId: "unique-id"         // Optional unique identifier
  }
]
```

### onBeforeCommand Handler

**Signature:**

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // commands: Array of command objects
  // context: Command context (sourceId, lineNumber, etc.)

  // Must return the command array (modified or unchanged)
  return commands;
});
```

**Context object:**

```javascript
{
  sourceId: 'client',      // 'client', 'job', 'macro', 'plugin'
  lineNumber: 42,          // Line number in G-code file (if from job)
  meta: { /* ... */ },     // Additional metadata
  commandId: 'unique-id'   // Command identifier
}
```

### Modifying Commands

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // Find original command
  const originalIndex = commands.findIndex(cmd => cmd.isOriginal);

  if (originalIndex !== -1) {
    const original = commands[originalIndex];

    // Check if it's an M6 tool change
    const parsed = ctx.utils.parseM6Command(original.command);
    if (parsed.matched) {
      ctx.log('Tool change detected:', parsed.toolNumber);

      // Modify the command (e.g., add comment)
      original.command = `${original.command} ; Tool ${parsed.toolNumber}`;
    }
  }

  return commands;
});
```

### Inserting Commands Before

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // Find M6 command
  const m6Index = commands.findIndex(cmd => {
    const parsed = ctx.utils.parseM6Command(cmd.command);
    return cmd.isOriginal && parsed.matched;
  });

  if (m6Index !== -1) {
    // Insert retract command before M6
    const retractCmd = {
      command: 'M9',                // Retract dust boot
      displayCommand: null,
      meta: { silent: true }        // Hide from terminal
    };

    commands.splice(m6Index, 0, retractCmd);
  }

  return commands;
});
```

### Appending Commands After

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // Find G28 home command
  const homeIndex = commands.findIndex(cmd =>
    cmd.isOriginal && cmd.command.trim().toUpperCase().startsWith('$H')
  );

  if (homeIndex !== -1) {
    // Append expand command after home
    const expandCmd = {
      command: 'M8\nG4 P1',         // Multi-line command: expand + delay
      displayCommand: null,
      meta: { silent: false }        // Show in terminal
    };

    commands.splice(homeIndex + 1, 0, expandCmd);
  }

  return commands;
});
```

### Multi-Line Commands

You can inject multiple commands as a single command object using newlines:

```javascript
const sequence = {
  command: 'M8\nG4 P1\nG0 Z5',     // Expand, delay 1s, move Z to safe height
  displayCommand: 'Expand Dust Boot Sequence',
  meta: { silent: false }
};

commands.push(sequence);
```

### Silent Commands

Use `meta.silent` to execute commands without showing in the terminal:

```javascript
{
  command: 'M8\nM9',
  displayCommand: null,
  meta: { silent: true }    // Won't appear in terminal
}
```

### Command Context

The `context` parameter provides information about the command source:

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  if (context.sourceId === 'job') {
    // Command is from a running G-code job
    ctx.log('Processing job command at line', context.lineNumber);
  } else if (context.sourceId === 'client') {
    // Command is from user clicking a button or typing
    ctx.log('Processing client command');
  } else if (context.sourceId === 'macro') {
    // Command is from a macro
    ctx.log('Processing macro command');
  }

  return commands;
});
```

---

## Event System

### Available Events

| Event | Description | Parameters |
|-------|-------------|------------|
| `onGcodeProgramLoad` | When G-code file is loaded/uploaded | `(content, context)` |
| `onBeforeJobStart` | Before job execution starts (future) | `(content, context)` |
| `onBeforeCommand` | Before command sent to controller | `(commands, context)` |
| `onAfterJobEnd` | After job ends | `(context)` |
| `message` | Message from plugin dialog | `(data)` |
| `ws:cnc-data` | Real-time CNC data | `(data)` |
| `ws:cnc-system-message` | CNC system messages/alarms | `(message)` |

### onGcodeProgramLoad

Transform the entire G-code file when it is loaded or uploaded. This is the primary event for post-processor plugins.

**When it fires:**
- When a file is uploaded via the UI
- When a file is loaded from the file list
- Before the file is cached and displayed in the visualizer

**Event Handler Signature:**

```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  // content: STRING - The entire file content as a single string
  // context: OBJECT - { filename, filePath, sourceId }

  // MUST RETURN: STRING - The modified file content
  return modifiedContent;
});
```

**⚠️ CRITICAL: Parameter Types**
- `content` is a **STRING** (the entire file as one string), NOT an array
- You must **return a STRING**, NOT an array or object
- Split content into lines using `content.split('\n')`
- Join lines back using `array.join('\n')` before returning

**Complete Example:**

```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  const settings = ctx.getSettings();

  ctx.log(`Processing file: ${context.filename}`);
  ctx.log(`Source: ${context.sourceId}`); // 'upload' or 'load'

  // Split string into lines
  const lines = content.split('\n');
  const processedLines = [];

  for (let line of lines) {
    line = line.trim();

    // Skip empty lines
    if (line === '') continue;

    // Strip comments if configured
    if (settings.stripComments && line.startsWith('(')) {
      continue;
    }

    // Transform manual tool changes
    if (settings.manualToolChange && line.match(/M6/i)) {
      const toolMatch = line.match(/T(\d+)/i);
      if (toolMatch) {
        line = `M0 (Insert Tool ${toolMatch[1]})`;
      }
    }

    // Adjust feed rates
    if (settings.feedMultiplier && line.match(/F[\d.]+/)) {
      line = line.replace(/F([\d.]+)/i, (match, feed) => {
        const adjusted = parseFloat(feed) * settings.feedMultiplier;
        return `F${adjusted.toFixed(1)}`;
      });
    }

    processedLines.push(line);
  }

  ctx.log(`Processed ${lines.length} → ${processedLines.length} lines`);

  // IMPORTANT: Join array back into string before returning
  return processedLines.join('\n');
});
```

**Context object:**
```javascript
{
  filename: "file.gcode",
  filePath: "/path/to/file.gcode",
  sourceId: "upload" | "load"  // 'upload' for new files, 'load' for existing
}
```

**Common Mistakes:**

❌ **WRONG** - Returning an array:
```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  const lines = content.split('\n');
  // Process lines...
  return lines;  // ERROR: Must return string, not array
});
```

❌ **WRONG** - Returning an object:
```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  const lines = content.split('\n');
  // Process lines...
  return { lines: lines };  // ERROR: Must return string, not object
});
```

✅ **CORRECT** - Returning a string:
```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  const lines = content.split('\n');
  // Process lines...
  return lines.join('\n');  // CORRECT: Returns string
});
```

**Use cases:**
- Converting CAM software output to machine-specific format
- Adjusting feed rates and spindle speeds
- Transforming tool change commands (automatic to manual)
- Adding machine-specific initialization sequences
- Stripping comments or debug information

### onBeforeJobStart

Reserved for future implementation. This event will fire when job execution actually starts (user clicks "Start Job"), not when files are loaded.

**Status:** Currently not implemented. For file-level post-processing, use `onGcodeProgramLoad` instead.

**Planned use case:** Dynamic adjustments based on machine state at job start time (e.g., adjusting based on current tool offset, workpiece coordinate system, etc.).

### onBeforeCommand

Intercept and modify commands before they're sent to the controller.

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  const settings = ctx.getSettings();

  // Find original command
  for (let i = 0; i < commands.length; i++) {
    const cmd = commands[i];

    if (cmd.isOriginal && cmd.command.includes('M6')) {
      ctx.log('Tool change detected');

      // Insert command before
      commands.splice(i, 0, {
        command: 'M9',
        meta: { silent: true }
      });

      break;
    }
  }

  return commands;
});
```

**Must return the command array** (modified or unchanged).

### onAfterJobEnd

Called when a G-code job completes, is stopped, or encounters an error.

```javascript
ctx.registerEventHandler('onAfterJobEnd', async (context) => {
  ctx.log(`Job ended: ${context.reason}`);

  if (context.reason === 'completed') {
    ctx.log('Job completed successfully');
  } else if (context.reason === 'stopped') {
    ctx.log('Job was stopped by user');
  } else if (context.reason === 'error') {
    ctx.log('Job failed:', context.error);
  }

  // Clean up plugin state
  // Reset flags, clear buffers, etc.
});
```

**Context object:**

```javascript
{
  filename: "file.gcode",
  totalLines: 1234,
  sourceId: "job",
  reason: "completed",    // 'completed', 'stopped', 'error'
  error: Error           // Only if reason === 'error'
}
```

### message

Receive messages from plugin dialogs (bidirectional communication).

```javascript
ctx.registerEventHandler('message', async (data) => {
  if (!data) return;

  if (data.event === 'start-probe') {
    ctx.log('Starting probe sequence');

    // Send G-code via REST API
    const appSettings = ctx.getAppSettings();
    const port = appSettings.senderPort || 8090;

    const response = await fetch(`http://localhost:${port}/api/send-command`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        command: 'G38.5 G91 Z50 F200',
        meta: { source: 'plugin-probe' }
      })
    });

    return { success: response.ok };
  }

  if (data.event === 'save-settings') {
    ctx.setSettings(data.payload);
    return { success: true };
  }
});
```

**Dialogs send messages using:**

```javascript
// In dialog <script> tag:
window.postMessage({
  type: 'plugin-message',
  data: {
    event: 'start-probe',
    payload: { distance: 50 }
  }
}, '*');
```

### WebSocket Events

Listen to real-time events from the CNC controller:

```javascript
// Raw CNC data
ctx.onWebSocketEvent('cnc-data', (data) => {
  ctx.log('Received:', data);

  if (typeof data === 'string' && data.includes('PARAM:5063')) {
    ctx.log('Probe completed');
  }
});

// System messages and alarms
ctx.onWebSocketEvent('cnc-system-message', (message) => {
  if (message.type === 'alarm') {
    ctx.log('ALARM:', message.code);
  }
});
```

---

## Settings Management

### Plugin Settings

Settings are automatically persisted to `plugin-config/{pluginId}/config.json`.

```javascript
// Get settings (returns {} if none exist)
const settings = ctx.getSettings();
const enabled = settings.enabled ?? true;  // Default value
const threshold = settings.threshold ?? 100;

// Save settings (merged with existing)
ctx.setSettings({
  enabled: false,
  threshold: 200
});
```

**Settings are merged**, not replaced:

```javascript
// Existing: { a: 1, b: 2 }
ctx.setSettings({ b: 3, c: 4 });
// Result: { a: 1, b: 3, c: 4 }
```

### Application Settings

Access global ncSender settings:

```javascript
const appSettings = ctx.getAppSettings();

// Common settings:
const unitsPreference = appSettings.unitsPreference;  // 'metric' or 'imperial'
const senderPort = appSettings.senderPort;           // REST API port (usually 8090)
const toolCount = appSettings.tool?.count;           // Number of tools
```

---

## Plugin Messages (MSG Protocol)

Plugins can send messages back to the ncSender application through the CNC controller using the MSG protocol. These messages are intercepted by the plugin manager and can trigger UI actions like showing modals or updating state.

### Message Format

**Required Format:** `[MSG:PLUGIN_<PluginCode>:<MESSAGE_ID>]`

The `PLUGIN_` prefix is **REQUIRED** as of ncSender v0.3.41+. This prefix distinguishes plugin messages from GRBL system messages like `[MSG:Homed:XY]`.

**Examples:**
- `[MSG:PLUGIN_RCS:LOAD_MESSAGE]` - Message from RapidChange ATC plugin
- `[MSG, PLUGIN_RCS:TOOL_CHANGE_COMPLETE]` - Alternative comma format
- `[MSG:PLUGIN_DUSTBOOT:EXTENDED]` - Message from dust boot plugin

**Components:**
- `PLUGIN_` - Required prefix (literal text)
- `PluginCode` - Your plugin's short identifier (typically 2-6 uppercase letters)
- `MESSAGE_ID` - The message identifier (uppercase letters, numbers, underscores)

### Sending Messages from Plugins

Plugin messages are typically sent through G-code commands that the controller echoes back. The most common approach is using `M117` (display message) or embedding messages in comments:

```javascript
export function onLoad(ctx) {
  // Example: Send a message when tool change is complete
  ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
    // After detecting tool change completion in your plugin logic...
    const notificationCommand = {
      command: 'M117 [MSG:PLUGIN_MYPLUG:TOOL_READY]',
      meta: {
        silent: true,
        sourceId: context.sourceId,
        isOriginal: false
      }
    };

    commands.push(notificationCommand);
    return commands;
  });
}
```

### Plugin Manager Behavior

When a message matching the `PLUGIN_` pattern is detected:

1. **Message is parsed** and extracted from CNC data stream
2. **Saved to settings** at `settings.pluginMessage`:
   ```javascript
   {
     pluginCode: "MYPLUG",
     messageId: "TOOL_READY",
     rawData: "[MSG:PLUGIN_MYPLUG:TOOL_READY]",
     timestamp: 1732169088519
   }
   ```
3. **Can trigger modals** via `ctx.showModal()` in response to the message
4. **Persisted across sessions** so modals can be restored after page reload

### Clearing Plugin Messages

Plugin messages saved to settings can be cleared using the special command:

```javascript
await ctx.sendGcode('$NCSENDER_CLEAR_MSG', { silent: true });
```

This is useful when a plugin modal is closed and you want to prevent it from reappearing on page reload.

### Common Use Cases

**1. Tool Change Notifications**
```javascript
// After tool change completes, notify the application
await ctx.sendGcode('M117 [MSG:PLUGIN_RCS:TOOL_CHANGE_COMPLETE]');
```

**2. Modal Triggers**
```javascript
// Trigger a modal to show instructions
await ctx.sendGcode('M117 [MSG:PLUGIN_RCS:LOAD_MESSAGE]');
// Then handle the message to display a modal
```

**3. State Updates**
```javascript
// Notify when accessory state changes
await ctx.sendGcode('M117 [MSG:PLUGIN_DUSTBOOT:EXTENDED]');
```

### Important Notes

- **GRBL messages are ignored**: Messages like `[MSG:Homed:XY]` without the `PLUGIN_` prefix are NOT intercepted
- **Case insensitive**: Pattern matching is case-insensitive
- **Both formats supported**: Comma and colon formats work: `[MSG:PLUGIN_X:Y]` or `[MSG, PLUGIN_X:Y]`
- **Version requirement**: Requires ncSender v0.3.41+ and plugins must set `minAppVersion: "0.3.41"`
- **Plugin code validation**: Only messages from loaded plugins are processed

---

## UI Integration

### Configuration UI

Register a persistent configuration UI shown in Settings > Plugins:

```javascript
export function onLoad(ctx) {
  ctx.registerConfigUI(`
    <!DOCTYPE html>
    <html>
    <head>
      <style>
        body {
          font-family: system-ui;
          padding: 20px;
          background: var(--color-surface);
          color: var(--color-text-primary);
        }
        .form-group {
          margin: 15px 0;
        }
        label {
          display: block;
          margin-bottom: 8px;
          font-weight: 600;
        }
        input {
          padding: 10px;
          width: 100%;
          background: var(--color-surface);
          border: 1px solid var(--color-border);
          color: var(--color-text-primary);
        }
      </style>
    </head>
    <body>
      <h2>Plugin Configuration</h2>

      <div class="form-group">
        <label for="threshold">Threshold:</label>
        <input type="number" id="threshold">
      </div>

      <script>
        // Load settings
        (async () => {
          const res = await fetch('/api/plugins/com.example.plugin/settings');
          const settings = await res.json();
          document.getElementById('threshold').value = settings.threshold || 100;
        })();

        // Auto-save on change
        document.getElementById('threshold').addEventListener('blur', async () => {
          await fetch('/api/plugins/com.example.plugin/settings', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              threshold: parseInt(document.getElementById('threshold').value)
            })
          });
        });
      </script>
    </body>
    </html>
  `);
}
```

### Dialogs

Display custom dialogs to users:

```javascript
ctx.showDialog('My Dialog', `
  <style>
    .container { padding: 20px; }
    button { padding: 12px 24px; background: var(--color-accent); color: white; border: none; }
  </style>

  <div class="container">
    <h2>Probe Tool</h2>
    <p>Click to start probing...</p>
    <button onclick="startProbe()">Start Probe</button>
  </div>

  <script>
    function startProbe() {
      window.postMessage({
        type: 'plugin-message',
        data: { event: 'start-probe' }
      }, '*');

      alert('Probe started!');
    }
  </script>
`);
```

### Closing Dialogs

```javascript
// From dialog JavaScript:
window.postMessage({type: 'close-plugin-dialog'}, '*');
```

### Tool Menu

Add custom tools to the Tools tab:

```javascript
ctx.registerToolMenu('My Tool', async () => {
  ctx.showDialog('My Tool', '<p>Tool interface...</p>');
});

// With options
ctx.registerToolMenu('Client-Only Tool', async () => {
  // Only the client who clicked sees the dialog
  ctx.showDialog('Personal Tool', '<p>Only for you</p>');
}, {
  clientOnly: true,                    // Dialog only for clicking client
  icon: '<svg>...</svg>'               // Custom SVG icon
});
```

**clientOnly vs Broadcast:**

- **Default (broadcast)**: All connected clients see the dialog
- **clientOnly: true**: Only the client who clicked sees the dialog

Use `clientOnly` for tools that require user input or generate client-specific content.

### CSS Variables

Use these CSS custom properties in dialogs for consistent theming:

```css
--color-surface          /* Background color */
--color-surface-muted    /* Muted background */
--color-text-primary     /* Primary text */
--color-text-secondary   /* Secondary text */
--color-border           /* Border color */
--color-accent           /* Accent/button color */
--gap-xs                 /* 8px spacing */
--gap-sm                 /* 16px spacing */
--gap-md                 /* 24px spacing */
--radius-small           /* Small border radius */
```

### Built-in UI Components

ncSender provides Web Components that plugins can use in their dialogs for consistent UI/UX:

#### nc-step-control

Step size and feed rate selector that automatically syncs across the application.

```html
<nc-step-control></nc-step-control>
```

**Features:**
- Step size chips (0.1mm, 1mm, 10mm)
- Feed rate dropdown (auto-adjusts based on step)
- Automatic unit conversion (metric/imperial)
- Syncs with other instances via events

**Styling:**

```css
/* Control size and alignment */
nc-step-control {
  width: 100%;
  display: flex;
  justify-content: center;
  transform: scale(0.95);  /* Scale down if needed */
}
```

**Events emitted:**

```javascript
// Listen for changes
window.addEventListener('nc:step-changed', (e) => {
  console.log('Step changed to:', e.detail.step);  // 0.1, 1, or 10
});

window.addEventListener('nc:feed-rate-changed', (e) => {
  console.log('Feed rate changed to:', e.detail.feedRate);  // e.g., 3000
});
```

#### nc-jog-control

XYZ jog controls that automatically sync with step and feed rate settings.

```html
<nc-jog-control></nc-jog-control>
```

**Features:**
- 3x3 XY joystick grid with diagonal movement
- Z+ / Z- buttons
- Center button for soft reset
- Auto-syncs with `nc-step-control`
- Uses current step size and feed rate

**Styling:**

```css
/* Standard styling */
nc-jog-control {
  display: block;
  width: 100%;
}
```

**Events emitted:**

```javascript
// Listen for soft reset
window.addEventListener('nc:soft-reset', () => {
  console.log('Soft reset triggered from jog center button');
});
```

**Complete example with both components:**

```javascript
ctx.showDialog('Probe Tool', `
  <style>
    .probe-container {
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 20px;
      align-items: center;
    }

    nc-step-control {
      max-width: 400px;
    }

    nc-jog-control {
      max-width: 300px;
    }
  </style>

  <div class="probe-container">
    <h3>Manual Positioning</h3>

    <!-- Step and feed rate controls -->
    <nc-step-control></nc-step-control>

    <!-- Jog controls (auto-syncs with step control) -->
    <nc-jog-control></nc-jog-control>

    <button onclick="startProbe()">Start Probe</button>
  </div>

  <script>
    // Listen for step changes
    window.addEventListener('nc:step-changed', (e) => {
      console.log('User selected step:', e.detail.step);
    });

    // Listen for feed rate changes
    window.addEventListener('nc:feed-rate-changed', (e) => {
      console.log('User selected feed rate:', e.detail.feedRate);
    });

    function startProbe() {
      window.postMessage({
        type: 'plugin-message',
        data: { event: 'start-probe' }
      }, '*');
    }
  </script>
`);
```

**How they work together:**

1. User changes step size in `nc-step-control`
2. `nc:step-changed` event is dispatched
3. `nc-jog-control` listens and updates its step size automatically
4. Feed rate is also auto-adjusted based on step size
5. All instances across the app stay in sync

**Default feed rates per step:**

- **0.1mm**: 500 mm/min (options: 300, 400, 500, 700, 1000)
- **1mm**: 3000 mm/min (options: 1000, 2000, 3000, 4000, 5000)
- **10mm**: 8000 mm/min (options: 6000, 7000, 8000, 9000, 10000)

---

## Real-Time Data Access

### Server State Updates

Plugin dialogs automatically receive server state updates:

```javascript
// In dialog <script> tag:
window.addEventListener('message', (event) => {
  if (!event.data || event.data.type !== 'server-state-update') return;

  const state = event.data.state;

  // Access machine coordinates
  if (state.machineCoordinates) {
    const { x, y, z } = state.machineCoordinates;
    document.getElementById('pos-x').textContent = x.toFixed(3);
    document.getElementById('pos-y').textContent = y.toFixed(3);
    document.getElementById('pos-z').textContent = z.toFixed(3);
  }

  // Check controller state
  if (state.controllerState) {
    console.log('Controller state:', state.controllerState); // 'Idle', 'Run', etc.
  }
});
```

### CNC Data Events

Receive raw CNC controller data in dialogs:

```javascript
// In dialog <script> tag:
window.addEventListener('message', (event) => {
  if (!event.data || event.data.type !== 'cnc-data') return;

  const cncData = event.data.data;

  // Parse probe results
  if (typeof cncData === 'string' && cncData.includes('PARAM:5063')) {
    console.log('Probe completed');
    // React to probe completion
  }

  // Check for 'ok' response
  if (cncData === 'ok') {
    console.log('Command completed');
  }
});
```

### Backend WebSocket Events

Listen to WebSocket events in the plugin backend:

```javascript
export function onLoad(ctx) {
  // Listen to CNC data
  ctx.onWebSocketEvent('cnc-data', (data) => {
    if (typeof data === 'string' && data.includes('alarm')) {
      ctx.log('Alarm detected:', data);
    }
  });

  // Listen to system messages
  ctx.onWebSocketEvent('cnc-system-message', (message) => {
    if (message.type === 'alarm') {
      ctx.log('ALARM:', message.code);
      ctx.broadcast('plugin:alarm-detected', { code: message.code });
    }
  });
}
```

---

## Distribution

### Publishing Your Plugin

**IMPORTANT**: ncSender only accepts plugins as **ZIP files**. You cannot install plugins from directories directly.

**1. GitHub Release with ZIP (Recommended)**

The best way to distribute plugins is via GitHub Releases:

1. Create a public GitHub repository
2. Add your plugin in `plugins/{pluginId}/` directory
3. Include `manifest.json`, `index.js`, and optional `icon.png`
4. Create a ZIP file of your plugin
5. Create a GitHub Release and attach the ZIP file
6. Share the direct ZIP download URL with users

**Creating the ZIP file:**

```bash
cd plugins
zip -r com.example.plugin.zip com.example.plugin/
```

**ZIP structure:**

```
com.example.plugin.zip
└── com.example.plugin/
    ├── manifest.json
    ├── index.js
    └── icon.png (optional)
```

**GitHub Release workflow:**

```bash
# 1. Create the ZIP
cd plugins
zip -r com.example.plugin.zip com.example.plugin/

# 2. Create a git tag
git tag v1.0.0
git push origin v1.0.0

# 3. Create GitHub Release
# Go to GitHub > Releases > Create Release
# Upload com.example.plugin.zip as an asset
```

**Share the direct ZIP URL** with users:

```
https://github.com/username/repo/releases/download/v1.0.0/com.example.plugin.zip
```

Users install via Settings > Plugins > Install Plugin > Paste the ZIP URL.

**2. Direct ZIP File Distribution**

You can distribute the ZIP file directly:

- Host on your website
- Share via cloud storage (Dropbox, Google Drive, etc.)
- Attach to forum posts or documentation

Users can:
- Download the ZIP file and install via Settings > Plugins > Upload ZIP
- Or paste the direct ZIP download URL

**3. Development Mode**

For plugin development, use the `DEV_PLUGINS_DIR` environment variable to load plugins from your project directory:

```bash
# macOS/Linux
export DEV_PLUGINS_DIR=/path/to/your/project/plugins
npm run dev

# Windows
set DEV_PLUGINS_DIR=C:\path\to\your\project\plugins
npm run dev
```

This allows hot-reloading during development without creating ZIP files.

**Development workflow:**

1. Set `DEV_PLUGINS_DIR` to your plugins directory
2. Make changes to your plugin
3. Use Settings > Plugins > Reload button to reload your plugin
4. Test changes immediately

**When ready to publish:**

1. Create ZIP file from your plugin directory
2. Create GitHub Release with the ZIP
3. Share the direct ZIP download URL

### Versioning

Follow semantic versioning (MAJOR.MINOR.PATCH):

```json
{
  "version": "1.2.3",
  "minAppVersion": "0.3.11"
}
```

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

---

## Examples

### Example 1: Auto Dust Boot Control

Automatically retract/expand dust boot during tool changes and rapid moves.

```javascript
let isToolChanging = false;

export function onLoad(ctx) {
  ctx.log('AutoDustBoot loaded');

  ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
    const settings = ctx.getSettings();
    const expandCmd = settings.expandCommand || 'M8';
    const retractCmd = settings.retractCommand || 'M9';
    const showInTerminal = settings.showAddedGCode ?? false;

    // Find M6 tool change
    const m6Index = commands.findIndex(cmd => {
      const parsed = ctx.utils.parseM6Command(cmd.command);
      return cmd.isOriginal && parsed.matched;
    });

    if (m6Index !== -1) {
      ctx.log('Tool change detected');
      isToolChanging = true;

      // Insert retract before M6
      commands.splice(m6Index, 0, {
        command: retractCmd,
        meta: { silent: !showInTerminal }
      });

      return commands;
    }

    // After tool change, expand on first XY movement
    if (isToolChanging && context.sourceId === 'job') {
      for (let i = 0; i < commands.length; i++) {
        const cmd = commands[i];
        const hasXY = /[XY][-+]?\d+/i.test(cmd.command);

        if (cmd.isOriginal && hasXY) {
          ctx.log('First XY movement after tool change');
          isToolChanging = false;

          // Insert expand after this movement
          commands.splice(i + 1, 0, {
            command: `${expandCmd}\nG4 P1`,  // Expand + 1s delay
            meta: { silent: !showInTerminal }
          });

          return commands;
        }
      }
    }

    return commands;
  });

  ctx.registerEventHandler('onAfterJobEnd', async () => {
    ctx.log('Job ended, resetting state');
    isToolChanging = false;
  });
}

export function onUnload() {
  isToolChanging = false;
}
```

### Example 2: Interactive Probe Tool

Tool with dialog, server communication, and real-time feedback.

```javascript
export function onLoad(ctx) {
  ctx.registerEventHandler('message', async (data) => {
    if (data.event === 'start-probe') {
      ctx.log('Starting probe');

      const appSettings = ctx.getAppSettings();
      const port = appSettings.senderPort || 8090;

      const response = await fetch(`http://localhost:${port}/api/send-command`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          command: 'G38.5 G91 Z50 F200\n$#=5063',
          meta: { source: 'probe-tool' }
        })
      });

      return { success: response.ok };
    }
  });

  ctx.registerToolMenu('Probe', async () => {
    ctx.showDialog('Probe Tool', `
      <style>
        .container { padding: 20px; }
        .coords { font-family: monospace; font-size: 1.2em; }
        button { padding: 12px 24px; background: var(--color-accent); color: white; border: none; }
      </style>

      <div class="container">
        <h2>Probe Tool</h2>
        <p>Machine Z: <span id="pos-z" class="coords">0.000</span></p>
        <button onclick="startProbe()">Start Probe</button>
        <p id="status"></p>
      </div>

      <script>
        // Listen for server state updates
        window.addEventListener('message', (event) => {
          if (event.data?.type === 'server-state-update') {
            const coords = event.data.state.machineCoordinates;
            if (coords) {
              document.getElementById('pos-z').textContent = coords.z.toFixed(3);
            }
          }

          // Listen for probe completion
          if (event.data?.type === 'cnc-data') {
            const data = event.data.data;
            if (typeof data === 'string' && data.includes('PARAM:5063')) {
              document.getElementById('status').textContent = 'Probe completed!';
            }
          }
        });

        function startProbe() {
          document.getElementById('status').textContent = 'Probing...';

          window.postMessage({
            type: 'plugin-message',
            data: { event: 'start-probe' }
          }, '*');
        }
      </script>
    `);
  }, { clientOnly: true });
}
```

### Example 3: Command Logger with Priority

Log commands with high priority to see raw input before other plugins modify it.

```javascript
export function onLoad(ctx) {
  let commandCount = 0;

  ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
    commandCount++;

    // Find original command
    const original = commands.find(cmd => cmd.isOriginal);
    if (original) {
      ctx.log(`[${commandCount}] ${context.sourceId}: ${original.command.trim()}`);
    }

    // Pass through unchanged
    return commands;
  });

  ctx.registerEventHandler('onAfterJobEnd', async (context) => {
    ctx.log(`Job ended: ${context.reason}, ${commandCount} commands processed`);
    commandCount = 0;
  });
}
```

**manifest.json:**

```json
{
  "id": "com.example.logger",
  "name": "Command Logger",
  "version": "1.0.0",
  "entry": "index.js",
  "category": "utility",
  "priority": 200,
  "events": ["onBeforeCommand", "onAfterJobEnd"]
}
```

With `priority: 200`, this logger executes before other plugins, showing the raw command stream.

---

## Common Mistakes and Troubleshooting

### Plugin Not Loading

**Problem:** Plugin installs successfully but doesn't modify G-code files.

**Solutions:**
1. ✅ Check that you're using `export function onLoad()`, NOT `module.exports`
2. ✅ Verify the event is registered with `ctx.registerEventHandler()`
3. ✅ Check the browser console and server logs for errors
4. ✅ Ensure `minAppVersion` in manifest.json is compatible with your ncSender version

### onGcodeProgramLoad Not Working

**Problem:** Event handler is registered but G-code files aren't being modified.

**Common Causes:**

❌ **WRONG** - Returning wrong type:
```javascript
// ERROR: Returning array instead of string
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  const lines = content.split('\n');
  return lines;  // Must be lines.join('\n')
});

// ERROR: Returning object instead of string
return { lines: processedLines };
```

✅ **CORRECT** - Returning string:
```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  const lines = content.split('\n');
  // Process lines...
  return lines.join('\n');  // Returns string
});
```

❌ **WRONG** - Wrong parameter names:
```javascript
// ERROR: Using wrong parameter structure
ctx.registerEventHandler('onGcodeProgramLoad', async (event) => {
  const { lines, filename } = event;  // 'lines' doesn't exist!
  return lines;
});
```

✅ **CORRECT** - Correct parameters:
```javascript
ctx.registerEventHandler('onGcodeProgramLoad', async (content, context) => {
  // content is a STRING
  // context has { filename, filePath, sourceId }
  const lines = content.split('\n');
  return lines.join('\n');
});
```

### Module Export Errors

**Problem:** Plugin fails to load with module errors.

❌ **WRONG** - CommonJS syntax:
```javascript
function onLoad(ctx) { ... }
module.exports = { onLoad, onUnload };
```

❌ **WRONG** - Default export:
```javascript
export default function onLoad(ctx) { ... }
```

✅ **CORRECT** - Named ES6 exports:
```javascript
export function onLoad(ctx) { ... }
export function onUnload() { ... }
```

### Event Handler Not Returning

**Problem:** Commands disappear or plugin breaks the command chain.

❌ **WRONG** - Missing return:
```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // Modify commands...
  // Missing return statement!
});
```

✅ **CORRECT** - Always return:
```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // Modify commands...
  return commands;  // Always return, even if unchanged
});
```

### Plugin Modifying Own Commands

**Problem:** Plugin processes commands it injected, causing infinite loops or unwanted behavior.

❌ **WRONG** - Not checking `isOriginal`:
```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  for (const cmd of commands) {
    if (cmd.command.includes('M6')) {  // Will match injected commands too!
      // Insert command...
    }
  }
  return commands;
});
```

✅ **CORRECT** - Check `isOriginal` flag:
```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  for (const cmd of commands) {
    if (cmd.isOriginal && cmd.command.includes('M6')) {  // Only original commands
      // Insert command...
    }
  }
  return commands;
});
```

### Quick Debugging Checklist

When your plugin isn't working:

1. ✅ Check server logs for errors (View > Developer > Toggle Developer Tools > Console)
2. ✅ Verify plugin is enabled in Settings > Plugins
3. ✅ Try reloading the plugin (Settings > Plugins > Reload button)
4. ✅ Add `ctx.log()` statements to trace execution
5. ✅ Check that event names match exactly (case-sensitive)
6. ✅ Verify return types (string for onGcodeProgramLoad, array for onBeforeCommand)
7. ✅ Look at working example plugins in the plugins directory

---

## Best Practices

### 1. Always Return Command Array

```javascript
// Good
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // ... modify commands ...
  return commands;
});

// Bad - breaks the chain
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  // ... modify commands ...
  // Missing return!
});
```

### 2. Check isOriginal Flag

Only process the original command, not injected commands:

```javascript
const m6Index = commands.findIndex(cmd => {
  const parsed = ctx.utils.parseM6Command(cmd.command);
  return cmd.isOriginal && parsed.matched;  // Check isOriginal!
});
```

### 3. Use Context for Flow Control

Different behavior for different sources:

```javascript
if (context.sourceId === 'job') {
  // Running from G-code file
} else if (context.sourceId === 'client') {
  // User clicked button or typed command
} else if (context.sourceId === 'macro') {
  // Macro execution
}
```

### 4. Clean Up in onUnload

```javascript
let interval = null;
let state = {};

export function onLoad(ctx) {
  interval = setInterval(() => {
    // Periodic task
  }, 5000);
}

export function onUnload() {
  if (interval) {
    clearInterval(interval);
    interval = null;
  }
  state = {};
}
```

### 5. Handle Errors Gracefully

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => {
  try {
    // Process commands
    return modifyCommands(commands);
  } catch (error) {
    ctx.log('Error processing commands:', error);
    return commands;  // Return unchanged on error
  }
});
```

### 6. Use Silent Meta for Internal Commands

```javascript
// Hide internal commands from terminal
{
  command: 'M9\nG4 P0.1\nM8',
  meta: { silent: true }
}

// Show in terminal
{
  command: 'G28',
  meta: { silent: false }
}
```

### 7. Respect Units Preference

```javascript
const appSettings = ctx.getAppSettings();
const isMetric = appSettings.unitsPreference === 'metric';

function convertToDisplay(mm) {
  return isMetric ? mm : mm * 0.0393701; // mm to inches
}
```

### 8. Use Priority for Dependencies

If your plugin depends on another plugin's output, set a lower priority:

```json
{
  "priority": 30
}
```

Higher priority plugins execute first.

### 9. Validate Settings

```javascript
const settings = ctx.getSettings();
const threshold = settings.threshold ?? 100;  // Default value
const enabled = settings.enabled !== false;   // Default true

if (typeof threshold !== 'number' || threshold < 0) {
  ctx.log('Invalid threshold, using default');
  threshold = 100;
}
```

### 10. Test with Different Sources

Test your plugin with commands from:
- Client (buttons, manual input)
- Jobs (G-code files)
- Macros
- Other plugins

---

## API Quick Reference

### Context Methods

```javascript
ctx.log(...args)
ctx.registerEventHandler(eventName, handler)
ctx.broadcast(eventName, data)
ctx.emitToClient(eventName, data)
ctx.getSettings()
ctx.setSettings(settings)
ctx.getAppSettings()
ctx.getMachineState()
ctx.showDialog(title, htmlContent, options)
ctx.registerToolMenu(label, callback, options)
ctx.registerConfigUI(htmlContent)
ctx.onWebSocketEvent(eventName, handler)
ctx.utils.parseM6Command(command)
```

### Event Handlers

```javascript
ctx.registerEventHandler('onBeforeCommand', async (commands, context) => { ... })
ctx.registerEventHandler('onAfterJobEnd', async (context) => { ... })
ctx.registerEventHandler('message', async (data) => { ... })
ctx.onWebSocketEvent('cnc-data', (data) => { ... })
ctx.onWebSocketEvent('cnc-system-message', (message) => { ... })
```

### REST API Endpoints

```bash
# Settings
GET /api/plugins/:pluginId/settings
PUT /api/plugins/:pluginId/settings

# Management
GET /api/plugins
POST /api/plugins/:pluginId/enable
POST /api/plugins/:pluginId/disable
POST /api/plugins/:pluginId/reload
DELETE /api/plugins/:pluginId

# Tool Menu
GET /api/plugins/tool-menu-items
POST /api/plugins/tool-menu-items/execute

# Send Command
POST /api/send-command
Body: { "command": "G28", "meta": { "source": "plugin" } }
```

---

**Happy Plugin Development!**

For questions and support, visit the [ncSender GitHub repository](https://github.com/siganberg/ncSender).
