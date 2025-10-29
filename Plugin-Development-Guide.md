# ncSender Plugin Development Guide

Complete guide for developing plugins for ncSender CNC controller software.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Plugin Structure](#plugin-structure)
- [Plugin Context API](#plugin-context-api)
- [Event System](#event-system)
- [WebSocket Events](#websocket-events)
- [Settings Management](#settings-management)
- [UI Integration](#ui-integration)
- [Tool Menu](#tool-menu)
- [REST API](#rest-api)
- [Examples](#examples)
- [Best Practices](#best-practices)

---

## Getting Started

### What is a Plugin?

An ncSender plugin is a JavaScript module that can:
- Hook into G-code job lifecycle events
- Modify G-code before it's sent to the controller
- Add custom tools to the Tools menu
- Provide configuration UIs
- Send commands to the CNC controller
- Listen to real-time controller events

### Plugin Installation Location

Plugins are installed in platform-specific directories:

- **macOS**: `~/Library/Application Support/ncSender/plugins/`
- **Linux**: `~/.config/ncSender/plugins/`
- **Windows**: `%APPDATA%\ncSender\plugins\`

### Minimum Plugin Structure

```
~/.ncSender/plugins/com.example.myplugin/
├── manifest.json    # Plugin metadata (required)
└── index.js         # Plugin code (required)
```

---

## Plugin Structure

### manifest.json

Every plugin requires a `manifest.json` file:

```json
{
  "id": "com.example.myplugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "entry": "index.js",
  "author": "Your Name",
  "description": "What this plugin does",
  "icon": "icon.svg",
  "events": [
    "onBeforeJobStart",
    "onBeforeGcodeLine",
    "onAfterGcodeLine",
    "onAfterJobEnd",
    "message"
  ],
  "permissions": ["gcode.modify"]
}
```

#### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier (reverse domain notation recommended) |
| `name` | string | Display name shown in UI |
| `version` | string | Semantic version (e.g., "1.0.0") |
| `entry` | string | Entry point JavaScript file (typically "index.js") |

#### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `author` | string | Plugin author name |
| `description` | string | Brief description of plugin functionality |
| `icon` | string | Path to icon file (SVG, PNG, JPG) |
| `events` | array | List of events this plugin handles |
| `permissions` | array | Required permissions (e.g., "gcode.modify") |

### index.js

The entry point file must export two functions:

```javascript
/**
 * Called when plugin loads
 * @param {Object} ctx - Plugin context object
 */
export function onLoad(ctx) {
  ctx.log('Plugin loaded');

  // Register event handlers, tool menu items, etc.
}

/**
 * Called when plugin unloads
 */
export function onUnload() {
  console.log('Plugin unloaded');

  // Clean up resources
}
```

---

## Plugin Context API

The `ctx` object passed to `onLoad()` provides access to all plugin functionality.

### Properties

```javascript
ctx.pluginId        // string: Your plugin's unique ID
ctx.manifest        // object: Your plugin's manifest.json data
```

### Logging

```javascript
ctx.log(...args)
// Logs with [PLUGIN:pluginId] prefix
// Example: ctx.log('Hello', { foo: 'bar' });
// Output: [timestamp] [PLUGIN:com.example.plugin] Hello { foo: 'bar' }
```

### Sending G-code Commands

```javascript
await ctx.sendGcode(gcode, options)
```

Sends G-code commands to the CNC controller.

**Parameters:**
- `gcode` (string): The G-code command(s) to send
- `options` (object, optional):
  - `commandId` (string): Unique identifier for this command
  - `displayCommand` (string): Human-readable name for UI
  - `meta` (object): Additional metadata
    - `sourceId` (string): Track command source (**Auto-generated if not provided**)
    - `autoInjected` (boolean): Mark as auto-injected
    - `jobControl` (boolean): Mark as job control command
    - And more...

**Returns:** Promise that resolves with controller response

**Automatic sourceId:**
- If you don't provide a `sourceId`, it will be automatically set to `plugin:<pluginId>`
- Example: For plugin `com.example.myplugin`, sourceId becomes `plugin:com.example.myplugin`
- This allows filtering and tracking plugin-generated commands in the console and logs

**Example:**
```javascript
// Simple usage - sourceId automatically set to 'plugin:com.example.myplugin'
await ctx.sendGcode('G28');

// With display command
await ctx.sendGcode('G28', {
  displayCommand: 'Home All Axes'
});

// With custom sourceId (overrides auto-generated one)
await ctx.sendGcode('G28', {
  displayCommand: 'Home All Axes',
  meta: {
    sourceId: 'custom-name',  // Optional: override default
    autoInjected: true
  }
});
```

### Broadcasting Events

```javascript
ctx.broadcast(eventName, data)
```

Broadcasts custom events to all connected WebSocket clients.

**Example:**
```javascript
ctx.broadcast('plugin:status-update', {
  status: 'processing',
  progress: 50
});
```

---

## Event System

Plugins can register handlers for job lifecycle events.

### Registering Event Handlers

```javascript
ctx.registerEventHandler(eventName, handler)
```

### Available Events

#### onBeforeJobStart

Called before a G-code job starts. Can modify the entire G-code content.

```javascript
ctx.registerEventHandler('onBeforeJobStart', async (gcode, context) => {
  ctx.log('Job starting:', context.filename);

  // Optionally modify G-code
  const modifiedGcode = '(Modified by plugin)\n' + gcode;

  return modifiedGcode; // Return modified or original
});
```

**Context object:**
```javascript
{
  filename: "file.gcode",           // Basename of file
  filePath: "/path/to/file.gcode",  // Full path
  sourceId: "gcode-runner"          // Source identifier
}
```

#### onBeforeGcodeLine

Called before each G-code line is sent to the controller. Can modify individual lines.

```javascript
ctx.registerEventHandler('onBeforeGcodeLine', async (line, context) => {
  // Modify line or inject commands
  if (line.includes('M6')) {
    await ctx.sendGcode('M7', { displayCommand: 'Enable coolant' });
  }

  return line; // Return modified or original line
});
```

**Context object:**
```javascript
{
  lineNumber: 42,        // 1-indexed line number
  filename: "file.gcode",
  sourceId: "gcode-runner"
}
```

#### onAfterGcodeLine

Called after each line completes. Cannot modify line, but can react to responses.

```javascript
ctx.registerEventHandler('onAfterGcodeLine', async (line, response, context) => {
  ctx.log(`Line ${context.lineNumber} completed:`, response);
});
```

**Parameters:**
- `line` (string): The G-code line that was sent
- `response` (object): Controller response
- `context` (object): Same as onBeforeGcodeLine

#### onAfterJobEnd

Called when job ends (for any reason).

```javascript
ctx.registerEventHandler('onAfterJobEnd', async (context) => {
  ctx.log(`Job ended: ${context.reason}`);

  if (context.reason === 'error') {
    ctx.log('Error:', context.error);
  }
});
```

**Context object:**
```javascript
{
  filename: "file.gcode",
  totalLines: 1234,       // Total lines processed
  sourceId: "gcode-runner",
  reason: "completed",    // 'completed', 'stopped', or 'error'
  error: Error           // Only present if reason === 'error'
}
```

#### message

Called when plugin dialogs send messages to the server-side plugin. This enables bidirectional communication between dialog UI and plugin backend.

```javascript
ctx.registerEventHandler('message', async (data) => {
  if (!data) return;

  // Handle different message types
  if (data.event === 'custom-action') {
    ctx.log('Custom action triggered:', data.payload);

    // Process the action
    const result = await performCustomAction(data.payload);

    // Optionally broadcast result back to clients
    ctx.broadcast('plugin:action-complete', result);

    return { success: true, result };
  }

  if (data.event === 'get-data') {
    const settings = ctx.getSettings();
    return { success: true, data: settings };
  }
});
```

**Message flow:**
1. Dialog JavaScript sends: `window.postMessage({type: 'plugin-message', data: {...}}, '*')`
2. PluginDialog component intercepts and forwards to WebSocket
3. Server-side plugin receives via 'message' event handler
4. Plugin can return data or broadcast events back to clients

**Data parameter:**
```javascript
{
  event: "custom-action",     // Event identifier
  payload: { /* ... */ }      // Event-specific data
}
```

**Example: Sending commands from dialog**
```javascript
// In dialog <script> tag:
window.postMessage({
  type: 'plugin-message',
  data: {
    event: 'send-gcode',
    payload: { command: 'G28' }
  }
}, '*');

// In plugin's onLoad():
ctx.registerEventHandler('message', async (data) => {
  if (data.event === 'send-gcode') {
    await ctx.sendGcode(data.payload.command);
    return { success: true };
  }
});
```

### Event Processing

- **onBeforeJobStart** and **onBeforeGcodeLine**: Events are chained - each plugin's handler receives the output of the previous plugin
- **onAfterGcodeLine** and **onAfterJobEnd**: All handlers run in parallel
- Errors in handlers are caught and logged but don't break other plugins

---

## WebSocket Events

Plugins can listen to real-time events from the CNC controller.

### Registering WebSocket Event Handlers

```javascript
ctx.onWebSocketEvent(eventName, handler)
```

### Available WebSocket Events

| Event | Description | Data |
|-------|-------------|------|
| `ws:cnc-data` | Raw data from CNC controller | String data from controller |
| `ws:cnc-system-message` | System messages, alarms, errors | Message object |
| `ws:cnc-response` | Responses to commands | Response data object |

**Example:**
```javascript
ctx.onWebSocketEvent('ws:cnc-data', (data) => {
  ctx.log('Received from controller:', data);
});

ctx.onWebSocketEvent('ws:cnc-system-message', (message) => {
  if (message.type === 'alarm') {
    ctx.log('ALARM:', message.code);
  }
});
```

### Custom Events to Clients

```javascript
ctx.emitToClient(eventName, data)
```

Emits custom events to all clients. Event name becomes: `plugin:{pluginId}:{eventName}`

**Example:**
```javascript
ctx.emitToClient('progress-update', { percent: 75 });
// Clients receive event: 'plugin:com.example.myplugin:progress-update'
```

---

## Settings Management

Plugins can store and retrieve persistent settings.

### Get Plugin Settings

```javascript
const settings = ctx.getSettings()
```

Returns plugin settings from `config.json`. Returns empty object `{}` if not yet set.

### Save Plugin Settings

```javascript
ctx.setSettings(settings)
```

Saves settings to plugin's `config.json` file. Settings are **merged** with existing settings.

**Example:**
```javascript
export function onLoad(ctx) {
  // Get saved settings with defaults
  const settings = ctx.getSettings();
  const enableFeature = settings.enableFeature ?? true;
  const threshold = settings.threshold ?? 100;

  // Save new settings
  ctx.setSettings({
    enableFeature: false,
    threshold: 200
  });
}
```

**Settings location:** `~/.ncSender/plugins/{pluginId}/config.json`

### Get App Settings

```javascript
const appSettings = ctx.getAppSettings()
```

Returns global ncSender application settings.

**Common settings:**
```javascript
{
  unitsPreference: 'metric',  // or 'imperial'
  numberOfTools: 6,
  pauseBeforeStop: 1000,      // milliseconds
  lastAlarmCode: 9            // if alarm occurred
  // ... other ncSender configuration
}
```

**Example:**
```javascript
const appSettings = ctx.getAppSettings();
const isMetric = appSettings.unitsPreference === 'metric';
const unit = isMetric ? 'mm' : 'in';

ctx.log(`Using ${unit} units`);
```

---

## UI Integration

### Dialogs

Display custom HTML dialogs to users.

```javascript
ctx.showDialog(title, htmlContent, options)
```

**Parameters:**
- `title` (string): Dialog title
- `htmlContent` (string): HTML content (can include CSS and JavaScript)
- `options` (object, optional): Currently unused

**Example:**
```javascript
ctx.showDialog('Hello', `
  <style>
    .my-content { padding: 20px; }
    button { padding: 10px 20px; }
  </style>
  <div class="my-content">
    <h2>Welcome!</h2>
    <p>This is a custom dialog.</p>
    <button onclick="alert('Clicked!')">Click Me</button>
  </div>
`);
```

### Dialog with Form

```javascript
ctx.showDialog('Settings', `
  <style>
    .form-group { margin: 15px 0; }
    label { display: block; margin-bottom: 5px; font-weight: bold; }
    input, textarea {
      width: 100%;
      padding: 8px;
      border: 1px solid var(--color-border);
      background: var(--color-surface);
      color: var(--color-text-primary);
    }
  </style>

  <div class="form-group">
    <label>Setting Name:</label>
    <input type="text" id="settingName" value="Default">
  </div>

  <div class="form-group">
    <label>Description:</label>
    <textarea id="description" rows="4"></textarea>
  </div>

  <button onclick="saveSettings()">Save</button>

  <script>
    async function saveSettings() {
      const settings = {
        name: document.getElementById('settingName').value,
        description: document.getElementById('description').value
      };

      await fetch('/api/plugins/com.example.myplugin/settings', {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(settings)
      });

      alert('Settings saved!');
      window.postMessage({type: 'close-plugin-dialog'}, '*');
    }
  </script>
`);
```

### Available CSS Variables for Theming

Use these CSS custom properties in your dialog HTML for consistent theming:

```css
--color-bg               /* Background color */
--color-surface          /* Surface/card background */
--color-surface-muted    /* Muted surface color */
--color-text-primary     /* Primary text color */
--color-text-secondary   /* Secondary text color */
--color-border           /* Border color */
--color-accent           /* Accent/highlight color */
--gap-xs                 /* 8px spacing */
--gap-sm                 /* 16px spacing */
--gap-md                 /* 24px spacing */
--gap-lg                 /* 32px spacing */
--radius-small           /* Small border radius */
--radius-medium          /* Medium border radius */
```

### Closing Dialogs

```javascript
// From within dialog JavaScript:
window.postMessage({type: 'close-plugin-dialog'}, '*');
```

### Dialog Communication with Server-Side Handlers

Plugin dialogs can communicate bidirectionally with server-side plugin handlers using the message passing API.

#### Sending Messages from Dialog to Server

From within your dialog's JavaScript, send messages to your server-side plugin handler:

```javascript
// Send message to server-side plugin
window.postMessage({
  type: 'plugin-message',
  data: {
    event: 'custom-event',
    payload: { foo: 'bar' }
  }
}, '*');
```

The message flow:
1. Dialog JavaScript calls `window.postMessage()`
2. PluginDialog component intercepts the message
3. Message is forwarded via WebSocket as `plugin:{pluginId}:message`
4. Server-side plugin handler receives the message

#### Registering Server-Side Message Handler

In your plugin's `onLoad()` function, register a handler for the 'message' event:

```javascript
export function onLoad(ctx) {
  ctx.registerEventHandler('message', async (data) => {
    if (!data) return;

    if (data.event === 'custom-event') {
      ctx.log('Received custom event:', data.payload);

      // Process the request
      const result = await doSomething(data.payload);

      // Optionally broadcast response back to clients
      ctx.broadcast('plugin:custom-response', result);

      return { success: true, result };
    }
  });
}
```

#### Complete Bidirectional Communication Example

```javascript
export function onLoad(ctx) {
  // Register server-side message handler
  ctx.registerEventHandler('message', async (data) => {
    if (data.event === 'auto-calibrate') {
      ctx.log('Auto-calibrate triggered');

      const settings = ctx.getSettings();
      const appSettings = ctx.getAppSettings();
      const port = appSettings.senderPort || 8090;

      // Send G-code command
      try {
        const response = await fetch(`http://localhost:${port}/api/send-command`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            command: 'G38.5 G91 Z50 F200\n$#=5063',
            meta: { source: 'plugin-auto-calibrate' }
          })
        });

        if (!response.ok) {
          throw new Error('Command failed');
        }

        ctx.log('Auto-calibrate command sent successfully');
        return { success: true };
      } catch (error) {
        ctx.log('Auto-calibrate failed:', error);
        return { success: false, error: error.message };
      }
    }
  });

  // Show dialog with communication
  ctx.registerToolMenu('Auto Calibrate', async () => {
    ctx.showDialog('Auto Calibrate', `
      <button id="calibrate-btn">Start Auto Calibrate</button>
      <div id="status"></div>

      <script>
        document.getElementById('calibrate-btn').addEventListener('click', () => {
          // Send message to server-side handler
          window.postMessage({
            type: 'plugin-message',
            data: {
              event: 'auto-calibrate',
              payload: {}
            }
          }, '*');

          document.getElementById('status').textContent = 'Calibrating...';
        });
      </script>
    `);
  });
}
```

### Receiving Real-Time CNC Data in Dialogs

Plugin dialogs can receive real-time data from the CNC controller via postMessage events.

#### Listening for CNC Data

The PluginDialog component automatically forwards all `cnc-data` events to plugin dialogs. Listen for these events in your dialog JavaScript:

```javascript
// In dialog <script> tag
window.addEventListener('message', (event) => {
  if (!event.data || event.data.type !== 'cnc-data') return;

  const cncData = event.data.data;
  console.log('Received CNC data:', cncData);

  // Process CNC data (it's a string from the controller)
  if (typeof cncData === 'string') {
    // Parse probe results
    if (cncData.includes('PARAM:5063')) {
      console.log('Probe completed, Z value updated');
      // React to probe completion
    }

    // Parse other CNC messages
    if (cncData.includes('ok')) {
      console.log('Command completed');
    }
  }
});
```

#### Example: Auto-Calculating Zones from Probe Data

```javascript
ctx.showDialog('Probe & Calculate', `
  <div>
    <button id="probe-btn">Start Probe</button>
    <p>Zone 1: <input id="zone1" type="text" readonly></p>
    <p>Zone 2: <input id="zone2" type="text" readonly></p>
  </div>

  <script>
    // Listen for CNC data
    window.addEventListener('message', (event) => {
      if (!event.data || event.data.type !== 'cnc-data') return;

      const cncData = event.data.data;

      // When probe completes, PARAM:5063 is sent
      if (typeof cncData === 'string' && cncData.includes('PARAM:5063')) {
        // Get current machine Z from server state
        const axisZ = document.getElementById('axis-z');
        const machineZ = parseFloat(axisZ.textContent);

        if (isFinite(machineZ)) {
          // Calculate zones based on probe result
          const zone1 = machineZ - 3;
          const zone2 = machineZ + 2;

          document.getElementById('zone1').value = zone1.toFixed(3);
          document.getElementById('zone2').value = zone2.toFixed(3);

          console.log('Zones calculated:', { zone1, zone2 });
        }
      }
    });

    // Send probe command
    document.getElementById('probe-btn').addEventListener('click', () => {
      window.postMessage({
        type: 'plugin-message',
        data: {
          event: 'start-probe',
          payload: {}
        }
      }, '*');
    });
  </script>
`);
```

### Accessing Server State in Dialogs

Plugin dialogs receive initial server state when opened and continuous updates as state changes.

#### Initial Server State

When a dialog opens, it automatically receives the current server state:

```javascript
// In dialog <script> tag
window.addEventListener('message', (event) => {
  if (!event.data || event.data.type !== 'server-state-update') return;

  const state = event.data.state;
  console.log('Server state:', state);

  // Access machine coordinates
  if (state.machineCoordinates) {
    const { x, y, z } = state.machineCoordinates;
    console.log('Machine position:', x, y, z);
  }

  // Access work coordinates
  if (state.workCoordinates) {
    const { x, y, z } = state.workCoordinates;
    console.log('Work position:', x, y, z);
  }

  // Check connection status
  if (state.connectionStatus) {
    console.log('Connected:', state.connectionStatus.connected);
  }
});
```

#### Displaying Live Machine Coordinates

```javascript
ctx.showDialog('Live Position', `
  <div>
    <h3>Machine Position</h3>
    <p>X: <span id="axis-x">0.000</span></p>
    <p>Y: <span id="axis-y">0.000</span></p>
    <p>Z: <span id="axis-z">0.000</span></p>
  </div>

  <script>
    // Update display from server state
    function updateAxisDisplay(coords) {
      if (!coords) return;

      const axisX = document.getElementById('axis-x');
      const axisY = document.getElementById('axis-y');
      const axisZ = document.getElementById('axis-z');

      if (axisX && coords.x !== undefined) {
        axisX.textContent = coords.x.toFixed(3);
      }
      if (axisY && coords.y !== undefined) {
        axisY.textContent = coords.y.toFixed(3);
      }
      if (axisZ && coords.z !== undefined) {
        axisZ.textContent = coords.z.toFixed(3);
      }
    }

    // Listen for server state updates
    window.addEventListener('message', (event) => {
      if (!event.data || event.data.type !== 'server-state-update') return;

      const state = event.data.state;

      // Extract coordinates from state
      if (state.machineCoordinates) {
        updateAxisDisplay(state.machineCoordinates);
      }
    });
  </script>
`);
```

#### Available Server State Properties

The server state object includes:

```javascript
{
  machineCoordinates: { x: 0, y: 0, z: 0 },
  workCoordinates: { x: 0, y: 0, z: 0 },
  connectionStatus: {
    connected: true,
    port: '/dev/ttyUSB0'
  },
  controllerState: 'Idle',  // or 'Run', 'Hold', 'Alarm', etc.
  feedRate: 1000,
  spindleSpeed: 12000,
  // ... other controller state
}
```

### Configuration UI

Register a persistent configuration UI shown in Settings > Plugins.

```javascript
ctx.registerConfigUI(htmlContent)
```

**Example:**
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
          background: var(--color-bg);
          color: var(--color-text-primary);
        }
        .form-group { margin: 15px 0; }
        input {
          padding: 8px;
          width: 100%;
          background: var(--color-surface);
          border: 1px solid var(--color-border);
          color: var(--color-text-primary);
        }
        button {
          padding: 10px 20px;
          background: var(--color-accent);
          color: white;
          border: none;
          cursor: pointer;
        }
      </style>
    </head>
    <body>
      <h2>Plugin Configuration</h2>

      <div class="form-group">
        <label>API Key:</label>
        <input type="text" id="apiKey">
      </div>

      <button onclick="saveConfig()">Save Configuration</button>

      <script>
        // Load current settings
        async function loadSettings() {
          const response = await fetch('/api/plugins/com.example.myplugin/settings');
          const settings = await response.json();
          document.getElementById('apiKey').value = settings.apiKey || '';
        }

        async function saveConfig() {
          const settings = {
            apiKey: document.getElementById('apiKey').value
          };

          await fetch('/api/plugins/com.example.myplugin/settings', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(settings)
          });

          alert('Configuration saved!');
        }

        loadSettings();
      </script>
    </body>
    </html>
  `);
}
```

---

## Tool Menu

Add custom actions to the Tools tab.

### Registering Tool Menu Items

```javascript
ctx.registerToolMenu(label, callback, options)
```

**Parameters:**
- `label` (string): Menu item label shown in UI
- `callback` (async function): Called when menu item is clicked
- `options` (object, optional):
  - `clientOnly` (boolean): If true, action only affects the client that clicked
  - `icon` (string): Custom SVG icon (as string)

**Example:**
```javascript
export function onLoad(ctx) {
  // Simple tool
  ctx.registerToolMenu('Home Machine', async () => {
    await ctx.sendGcode('G28', {
      displayCommand: 'Home All Axes'
    });
    ctx.showDialog('Success', '<p>Machine homed!</p>');
  });

  // Tool with custom icon
  const customIcon = '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 16 16"><circle cx="8" cy="8" r="6"/></svg>';

  ctx.registerToolMenu('Custom Action', async () => {
    // Your code here
  }, {
    clientOnly: true,
    icon: customIcon
  });
}
```

### Client-Only vs Broadcast Tools

**Broadcast (default):**
```javascript
ctx.registerToolMenu('Broadcast Tool', async () => {
  // Dialog shown to ALL connected clients
  ctx.showDialog('For Everyone', '<p>All clients see this</p>');
});
```

**Client-Only:**
```javascript
ctx.registerToolMenu('Personal Tool', async () => {
  // Dialog only shown to the client who clicked
  ctx.showDialog('Just for You', '<p>Only you see this</p>');
}, { clientOnly: true });
```

Use `clientOnly: true` for tools that:
- Generate G-code based on user input (surfacing, drilling patterns)
- Show client-specific information
- Require user interaction before proceeding

---

## REST API

Plugins can be managed via REST API endpoints.

### Plugin Management

```bash
# List all installed plugins
GET /api/plugins

# Get loaded plugins
GET /api/plugins/loaded

# Enable plugin
POST /api/plugins/:pluginId/enable

# Disable plugin
POST /api/plugins/:pluginId/disable

# Reload plugin
POST /api/plugins/:pluginId/reload

# Uninstall plugin
DELETE /api/plugins/:pluginId
```

### Settings API

```bash
# Get plugin settings
GET /api/plugins/:pluginId/settings

# Update plugin settings
PUT /api/plugins/:pluginId/settings
Content-Type: application/json
Body: { "key": "value" }
```

### UI APIs

```bash
# Get plugin config UI HTML
GET /api/plugins/:pluginId/config-ui

# Check if plugin has config UI
GET /api/plugins/:pluginId/has-config

# Get plugin icon
GET /api/plugins/:pluginId/icon
```

### Tool Menu API

```bash
# Get all tool menu items
GET /api/plugins/tool-menu-items

# Execute tool menu item
POST /api/plugins/tool-menu-items/execute
Content-Type: application/json
Body: {
  "pluginId": "com.example.plugin",
  "label": "Menu Item Label"
}
```

### Installation API

```bash
# Install plugin from ZIP file
POST /api/plugins/install
Content-Type: multipart/form-data
Body: plugin=<zip-file>

# Install plugin from GitHub URL
POST /api/plugins/install-from-github
Content-Type: application/json
Body: {
  "url": "https://github.com/owner/repo/tree/main/path/to/plugin"
}

# Register existing plugin directory
POST /api/plugins/:pluginId/register
```

**Installing from GitHub:**

Users can install plugins directly from GitHub repositories using the UI or API. The GitHub URL installation:

- Only supports the `main` branch for security reasons
- Downloads the repository as a ZIP file
- Extracts the specified plugin directory
- Validates the manifest
- Automatically enables the plugin

**Example GitHub URLs:**
```
https://github.com/siganberg/ncSender/tree/main/plugins/com.ncsender.autodustboot
https://github.com/siganberg/ncSender/tree/main/plugins/com.ncsender.surfacing
```

---

## Plugin Distribution

### Publishing Your Plugin

There are three ways to distribute your plugin to users:

#### 1. GitHub Repository (Recommended)

The easiest way to share your plugin is through a GitHub repository:

1. Create a public GitHub repository
2. Add your plugin in a dedicated folder (e.g., `plugins/com.yourname.pluginname/`)
3. Include `manifest.json`, `index.js`, and optional `icon.svg`
4. Share the GitHub URL with users

**Example URL format:**
```
https://github.com/username/repository/tree/main/plugins/com.yourname.pluginname
```

Users can install directly from ncSender:
- Open Settings > Plugins
- Click "Install Plugin"
- Switch to "GitHub URL" tab
- Paste your plugin's GitHub URL
- Click "Install from GitHub"

**Advantages:**
- No need to create ZIP files manually
- Users always get the latest version
- Easy updates via git
- Version control history

#### 2. ZIP File Distribution

Package your plugin as a ZIP file for direct distribution:

```bash
cd ~/Library/Application Support/ncSender/plugins
zip -r com.example.myplugin.zip com.example.myplugin/
```

**ZIP structure:**
```
com.example.myplugin.zip
└── com.example.myplugin/
    ├── manifest.json
    ├── index.js
    ├── icon.svg (optional)
    └── README.md (optional)
```

Users can install via:
- Settings > Plugins > Install Plugin > ZIP File tab
- Select your ZIP file

#### 3. Manual Installation

For development or private plugins, users can manually copy the plugin directory:

```bash
# macOS
cp -r com.example.myplugin ~/Library/Application Support/ncSender/plugins/

# Linux
cp -r com.example.myplugin ~/.config/ncSender/plugins/

# Windows
xcopy com.example.myplugin %APPDATA%\ncSender\plugins\com.example.myplugin /E /I
```

After copying, users need to:
- Restart ncSender, or
- Use the "Reload" button in Settings > Plugins

### Plugin Registration

After installation, plugins must be registered and enabled. This happens automatically when installing via:
- GitHub URL
- ZIP file upload
- API endpoints

For manual installations, use the register endpoint:

```bash
POST /api/plugins/com.example.myplugin/register
```

### Publishing Guidelines

When publishing your plugin:

1. **Documentation**
   - Include a README.md explaining what the plugin does
   - Document all configuration options
   - Provide usage examples
   - List any dependencies or requirements

2. **Versioning**
   - Use semantic versioning (MAJOR.MINOR.PATCH)
   - Update version in manifest.json for each release
   - Consider using git tags for releases

3. **Icon**
   - Provide an icon.svg for better UI integration
   - Use 64x64px viewBox for consistency
   - Keep it simple and recognizable

4. **Testing**
   - Test with both metric and imperial units
   - Test with different G-code files
   - Test plugin reload/disable/enable
   - Test on different platforms if possible

5. **Security**
   - Never include hardcoded credentials
   - Validate all user inputs
   - Use ctx.log() for debugging, not console.log()
   - Handle errors gracefully

### Example Plugin Repository Structure

```
my-ncsender-plugin/
├── README.md                           # Plugin documentation
├── LICENSE                             # Plugin license
└── plugins/
    └── com.example.myplugin/
        ├── manifest.json               # Required
        ├── index.js                    # Required
        ├── icon.svg                    # Optional but recommended
        ├── README.md                   # Plugin-specific docs
        └── examples/                   # Optional examples
            └── sample-config.json
```

---

## Examples

### Example 1: Simple Job Logger

Log job start/end times and line counts.

```javascript
let jobStartTime = null;
let lineCount = 0;

export function onLoad(ctx) {
  ctx.registerEventHandler('onBeforeJobStart', async (gcode, context) => {
    jobStartTime = Date.now();
    lineCount = 0;
    ctx.log('Job started:', context.filename);
    return gcode;
  });

  ctx.registerEventHandler('onBeforeGcodeLine', async (line, context) => {
    lineCount++;
    return line;
  });

  ctx.registerEventHandler('onAfterJobEnd', async (context) => {
    const duration = ((Date.now() - jobStartTime) / 1000).toFixed(2);
    ctx.log(`Job completed in ${duration}s, ${lineCount} lines`);
  });
}

export function onUnload() {
  console.log('Job logger unloaded');
}
```

### Example 2: Auto Tool Change Commands

Automatically inject commands before/after tool changes.

```javascript
export function onLoad(ctx) {
  // Register config UI for user to set commands
  ctx.registerConfigUI(`
    <html>
    <body>
      <h3>Auto Tool Change Configuration</h3>
      <label>Before Tool Change (M6):</label>
      <textarea id="beforeM6" rows="4"></textarea>
      <br>
      <label>After Tool Change:</label>
      <textarea id="afterM6" rows="4"></textarea>
      <br>
      <button onclick="save()">Save</button>

      <script>
        fetch('/api/plugins/com.example.autotoolchange/settings')
          .then(r => r.json())
          .then(s => {
            document.getElementById('beforeM6').value = s.beforeM6 || '';
            document.getElementById('afterM6').value = s.afterM6 || '';
          });

        function save() {
          fetch('/api/plugins/com.example.autotoolchange/settings', {
            method: 'PUT',
            headers: {'Content-Type': 'application/json'},
            body: JSON.stringify({
              beforeM6: document.getElementById('beforeM6').value,
              afterM6: document.getElementById('afterM6').value
            })
          });
        }
      </script>
    </body>
    </html>
  `);

  ctx.registerEventHandler('onBeforeGcodeLine', async (line, context) => {
    if (line.trim().toUpperCase().includes('M6')) {
      const settings = ctx.getSettings();

      // Inject commands before M6
      const beforeCommands = (settings.beforeM6 || '').split('\n');
      for (const cmd of beforeCommands) {
        if (cmd.trim()) {
          await ctx.sendGcode(cmd, {
            displayCommand: `${cmd} (Before tool change)`,
            meta: { autoInjected: true }
          });
        }
      }
    }

    return line;
  });
}

export function onUnload() {
  console.log('Auto tool change unloaded');
}
```

### Example 3: Surfacing Tool Generator

Add a tool menu item that generates surfacing G-code.

```javascript
export function onLoad(ctx) {
  ctx.registerToolMenu('Surfacing', async () => {
    const settings = ctx.getSettings() || {};

    ctx.showDialog('Surfacing Operation', `
      <style>
        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 10px 0; }
        label { font-weight: bold; }
        input { padding: 5px; }
      </style>

      <div class="form-row">
        <div>
          <label>Width (mm):</label>
          <input type="number" id="width" value="${settings.width || 100}">
        </div>
        <div>
          <label>Height (mm):</label>
          <input type="number" id="height" value="${settings.height || 100}">
        </div>
      </div>

      <div class="form-row">
        <div>
          <label>Depth (mm):</label>
          <input type="number" id="depth" value="${settings.depth || 0.5}" step="0.1">
        </div>
        <div>
          <label>Stepover (%):</label>
          <input type="number" id="stepover" value="${settings.stepover || 50}">
        </div>
      </div>

      <button onclick="generate()">Generate G-code</button>

      <script>
        function generate() {
          const width = parseFloat(document.getElementById('width').value);
          const height = parseFloat(document.getElementById('height').value);
          const depth = parseFloat(document.getElementById('depth').value);
          const stepover = parseFloat(document.getElementById('stepover').value);

          // Save settings
          fetch('/api/plugins/com.example.surfacing/settings', {
            method: 'PUT',
            headers: {'Content-Type': 'application/json'},
            body: JSON.stringify({ width, height, depth, stepover })
          });

          // Generate G-code
          let gcode = '; Surfacing operation\\n';
          gcode += 'G90 G21 ; Absolute mode, metric\\n';
          gcode += 'G0 Z5 ; Safe height\\n';
          gcode += 'M3 S12000 ; Start spindle\\n';
          gcode += 'G4 P3 ; Wait 3 seconds\\n';

          const toolDiameter = 25.4; // Example: 1" tool
          const stepDistance = toolDiameter * (stepover / 100);
          const passes = Math.ceil(height / stepDistance);

          for (let i = 0; i < passes; i++) {
            const y = i * stepDistance;
            gcode += \`G0 Y\${y.toFixed(3)}\\n\`;
            gcode += \`G1 Z-\${depth.toFixed(3)} F500\\n\`;
            gcode += \`G1 X\${width.toFixed(3)} F2000\\n\`;
            gcode += 'G0 Z5\\n';
          }

          gcode += 'M5 ; Stop spindle\\n';
          gcode += 'G0 Z10\\n';
          gcode += 'G0 X0 Y0\\n';

          // Upload G-code
          const blob = new Blob([gcode], { type: 'text/plain' });
          const formData = new FormData();
          formData.append('file', blob, 'surfacing.gcode');

          fetch('/api/gcode-files/upload', {
            method: 'POST',
            body: formData
          }).then(() => {
            alert('Surfacing G-code generated!');
            window.postMessage({type: 'close-plugin-dialog'}, '*');
          });
        }
      </script>
    `);
  }, {
    clientOnly: true,
    icon: '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 16 16"><rect x="2" y="4" width="12" height="8" fill="none" stroke="currentColor"/><line x1="2" y1="6" x2="14" y2="6" stroke="currentColor"/><line x1="2" y1="8" x2="14" y2="8" stroke="currentColor"/><line x1="2" y1="10" x2="14" y2="10" stroke="currentColor"/></svg>'
  });
}

export function onUnload() {
  console.log('Surfacing tool unloaded');
}
```

### Example 4: Progress Monitor

Monitor job progress via WebSocket events.

```javascript
export function onLoad(ctx) {
  let totalLines = 0;
  let currentLine = 0;

  ctx.registerEventHandler('onBeforeJobStart', async (gcode, context) => {
    totalLines = gcode.split('\n').length;
    currentLine = 0;
    ctx.emitToClient('progress', { percent: 0, line: 0, total: totalLines });
    return gcode;
  });

  ctx.registerEventHandler('onAfterGcodeLine', async (line, response, context) => {
    currentLine = context.lineNumber;
    const percent = Math.round((currentLine / totalLines) * 100);

    if (currentLine % 10 === 0) { // Update every 10 lines
      ctx.emitToClient('progress', {
        percent,
        line: currentLine,
        total: totalLines
      });
    }
  });

  ctx.registerEventHandler('onAfterJobEnd', async (context) => {
    ctx.emitToClient('progress', {
      percent: 100,
      line: totalLines,
      total: totalLines,
      completed: true
    });
  });

  // Listen to controller alarms
  ctx.onWebSocketEvent('ws:cnc-system-message', (message) => {
    if (message.type === 'alarm') {
      ctx.log('ALARM DETECTED:', message.code);
      ctx.emitToClient('alarm', { code: message.code });
    }
  });
}

export function onUnload() {
  console.log('Progress monitor unloaded');
}
```

### Example 5: Interactive Probe Tool with Real-Time Feedback

Complete example showing bidirectional communication, real-time CNC data, and server state updates.

```javascript
export function onLoad(ctx) {
  // Register message handler for dialog commands
  ctx.registerEventHandler('message', async (data) => {
    if (!data) return;

    // Handle probe command from dialog
    if (data.event === 'start-probe') {
      ctx.log('Starting probe sequence');

      const settings = ctx.getSettings();
      const appSettings = ctx.getAppSettings();
      const port = appSettings.senderPort || 8090;

      // Probe sequence: move down until contact, then report position
      const probeGCode = `
        G38.5 G91 Z50 F200
        $#=5063
      `.trim();

      try {
        const response = await fetch(`http://localhost:${port}/api/send-command`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            command: probeGCode,
            meta: { source: 'probe-tool' }
          })
        });

        if (!response.ok) {
          throw new Error('Probe command failed');
        }

        ctx.log('Probe sequence started');
        return { success: true };
      } catch (error) {
        ctx.log('Probe failed:', error);
        return { success: false, error: error.message };
      }
    }

    // Handle save-position command
    if (data.event === 'save-position') {
      const { name, x, y, z } = data.payload;
      ctx.log(`Saving position ${name}:`, { x, y, z });

      const settings = ctx.getSettings();
      const positions = settings.savedPositions || {};
      positions[name] = { x, y, z };

      ctx.setSettings({
        ...settings,
        savedPositions: positions
      });

      ctx.log('Position saved successfully');
      return { success: true };
    }
  });

  // Register tool menu item
  ctx.registerToolMenu('Probe Tool', async () => {
    const settings = ctx.getSettings();
    const savedPositions = settings.savedPositions || {};

    ctx.showDialog('Probe Tool', `
      <style>
        .probe-container {
          padding: 20px;
          display: flex;
          flex-direction: column;
          gap: 20px;
        }
        .position-display {
          display: grid;
          grid-template-columns: repeat(3, 1fr);
          gap: 10px;
          padding: 15px;
          background: var(--color-surface-muted);
          border-radius: var(--radius-small);
        }
        .axis-label {
          font-weight: bold;
          color: var(--color-text-secondary);
        }
        .axis-value {
          font-size: 1.2em;
          font-family: monospace;
          color: var(--color-text-primary);
        }
        .button-group {
          display: flex;
          gap: 10px;
        }
        button {
          flex: 1;
          padding: 12px;
          background: var(--color-accent);
          color: white;
          border: none;
          border-radius: var(--radius-small);
          cursor: pointer;
          font-weight: 500;
        }
        button:disabled {
          opacity: 0.5;
          cursor: not-allowed;
        }
        button.secondary {
          background: var(--color-surface-muted);
          color: var(--color-text-primary);
        }
        #status {
          padding: 10px;
          border-radius: var(--radius-small);
          text-align: center;
        }
        .success { background: #10b981; color: white; }
        .error { background: #ef4444; color: white; }
        .info { background: var(--color-surface-muted); }
        .saved-positions {
          margin-top: 20px;
        }
        .position-item {
          display: flex;
          justify-content: space-between;
          padding: 8px;
          background: var(--color-surface-muted);
          margin-bottom: 5px;
          border-radius: var(--radius-small);
        }
      </style>

      <div class="probe-container">
        <h3>Current Position</h3>
        <div class="position-display">
          <div>
            <div class="axis-label">X</div>
            <div class="axis-value" id="axis-x">0.000</div>
          </div>
          <div>
            <div class="axis-label">Y</div>
            <div class="axis-value" id="axis-y">0.000</div>
          </div>
          <div>
            <div class="axis-label">Z</div>
            <div class="axis-value" id="axis-z">0.000</div>
          </div>
        </div>

        <div class="button-group">
          <button id="probe-btn">Start Probe</button>
          <button id="save-btn" class="secondary">Save Position</button>
        </div>

        <div id="status" class="info" style="display: none;"></div>

        <div class="saved-positions">
          <h4>Saved Positions</h4>
          <div id="positions-list"></div>
        </div>
      </div>

      <script>
        const savedPositions = ${JSON.stringify(savedPositions)};

        // Display saved positions
        function updatePositionsList() {
          const list = document.getElementById('positions-list');
          list.innerHTML = '';

          for (const [name, pos] of Object.entries(savedPositions)) {
            const item = document.createElement('div');
            item.className = 'position-item';
            item.innerHTML = \`
              <span>\${name}</span>
              <span>X: \${pos.x.toFixed(3)} Y: \${pos.y.toFixed(3)} Z: \${pos.z.toFixed(3)}</span>
            \`;
            list.appendChild(item);
          }
        }

        updatePositionsList();

        // Update axis display from server state
        function updateAxisDisplay(coords) {
          if (!coords) return;

          const axisX = document.getElementById('axis-x');
          const axisY = document.getElementById('axis-y');
          const axisZ = document.getElementById('axis-z');

          if (axisX && coords.x !== undefined) {
            axisX.textContent = coords.x.toFixed(3);
          }
          if (axisY && coords.y !== undefined) {
            axisY.textContent = coords.y.toFixed(3);
          }
          if (axisZ && coords.z !== undefined) {
            axisZ.textContent = coords.z.toFixed(3);
          }
        }

        // Show status message
        function showStatus(message, type) {
          const status = document.getElementById('status');
          status.textContent = message;
          status.className = type;
          status.style.display = 'block';

          setTimeout(() => {
            status.style.display = 'none';
          }, 3000);
        }

        // Listen for server state updates
        window.addEventListener('message', (event) => {
          if (!event.data) return;

          // Handle server state updates
          if (event.data.type === 'server-state-update') {
            const state = event.data.state;
            if (state.machineCoordinates) {
              updateAxisDisplay(state.machineCoordinates);
            }
          }

          // Handle CNC data for probe completion
          if (event.data.type === 'cnc-data') {
            const cncData = event.data.data;

            if (typeof cncData === 'string' && cncData.includes('PARAM:5063')) {
              showStatus('Probe completed successfully!', 'success');

              // Get final position
              const axisZ = document.getElementById('axis-z');
              const zValue = parseFloat(axisZ.textContent);

              if (isFinite(zValue)) {
                console.log('Probe Z position:', zValue);
              }
            }
          }
        });

        // Start probe button
        document.getElementById('probe-btn').addEventListener('click', () => {
          const btn = document.getElementById('probe-btn');
          btn.disabled = true;

          showStatus('Starting probe sequence...', 'info');

          // Send probe command to server
          window.postMessage({
            type: 'plugin-message',
            data: {
              event: 'start-probe',
              payload: {}
            }
          }, '*');

          // Re-enable button after 3 seconds
          setTimeout(() => {
            btn.disabled = false;
          }, 3000);
        });

        // Save position button
        document.getElementById('save-btn').addEventListener('click', () => {
          const name = prompt('Enter position name:');
          if (!name) return;

          const x = parseFloat(document.getElementById('axis-x').textContent);
          const y = parseFloat(document.getElementById('axis-y').textContent);
          const z = parseFloat(document.getElementById('axis-z').textContent);

          // Send save command to server
          window.postMessage({
            type: 'plugin-message',
            data: {
              event: 'save-position',
              payload: { name, x, y, z }
            }
          }, '*');

          showStatus(\`Position "\${name}" saved!\`, 'success');

          // Add to local list
          savedPositions[name] = { x, y, z };
          updatePositionsList();
        });
      </script>
    `);
  }, {
    clientOnly: true,
    icon: '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 16 16"><circle cx="8" cy="8" r="2"/><path d="M8 1v3M8 12v3M1 8h3M12 8h3" stroke="currentColor" stroke-width="2"/></svg>'
  });
}

export function onUnload() {
  console.log('Probe tool unloaded');
}
```

**This example demonstrates:**
- Bidirectional communication (dialog ↔ server handler)
- Real-time server state updates (live position display)
- CNC data monitoring (probe completion detection)
- Settings persistence (saved positions)
- Modern UI patterns (status messages, button states)
- Error handling and user feedback

---

## Best Practices

### 1. Use ctx.log() for Logging

Always use `ctx.log()` instead of `console.log()` for plugin output. This ensures logs are properly prefixed.

```javascript
// Good
ctx.log('Processing line:', lineNumber);

// Avoid
console.log('Processing line:', lineNumber);
```

### 2. Handle Errors Gracefully

Wrap async operations in try-catch blocks.

```javascript
ctx.registerEventHandler('onBeforeGcodeLine', async (line, context) => {
  try {
    if (needsSpecialHandling(line)) {
      await ctx.sendGcode('G4 P0.5'); // Dwell
    }
  } catch (error) {
    ctx.log('Error handling line:', error.message);
  }
  return line;
});
```

### 3. Validate User Input

Always validate and sanitize user input from dialogs.

```javascript
const width = parseFloat(document.getElementById('width').value);
if (isNaN(width) || width <= 0) {
  alert('Width must be a positive number');
  return;
}
```

### 4. Use Settings for Persistence

Store user preferences in plugin settings, not in memory.

```javascript
// Save user preferences
ctx.setSettings({
  lastWidth: 100,
  lastHeight: 100,
  preferredFeedRate: 2000
});

// Load with defaults
const settings = ctx.getSettings();
const width = settings.lastWidth || 100;
```

### 5. sourceId is Auto-Generated

The `sourceId` field is automatically set to `plugin:<pluginId>` for all commands sent via `ctx.sendGcode()`. This helps track which plugin sent which command.

```javascript
// Auto-tagged as 'plugin:com.example.myplugin'
await ctx.sendGcode('G28');

// Only override if you have a specific reason
await ctx.sendGcode('G28', {
  meta: { sourceId: 'custom-workflow' }  // Rarely needed
});
```

**Benefits:**
- Commands are automatically categorized and filterable in logs
- Console can show/hide plugin commands separately
- Plugin event handlers can filter by sourceId
- Debugging is easier when you can see which plugin sent what

### 6. Clean Up in onUnload

Release resources and clear state when plugin unloads.

```javascript
let interval = null;

export function onLoad(ctx) {
  interval = setInterval(() => {
    ctx.log('Periodic task');
  }, 5000);
}

export function onUnload() {
  if (interval) {
    clearInterval(interval);
    interval = null;
  }
}
```

### 7. Respect Units Preference

Always check user's units preference and convert accordingly.

```javascript
const appSettings = ctx.getAppSettings();
const isMetric = appSettings.unitsPreference === 'metric';

function convertToDisplay(mm) {
  return isMetric ? mm : mm * 0.0393701; // mm to inches
}

function convertToMetric(value) {
  return isMetric ? value : value / 0.0393701; // inches to mm
}
```

### 7. Use Semantic Versioning

Follow semantic versioning (MAJOR.MINOR.PATCH) in manifest.json.

```json
{
  "version": "1.2.3"
}
```

- MAJOR: Breaking changes
- MINOR: New features (backward compatible)
- PATCH: Bug fixes

### 8. Provide Configuration UI

For plugins with settings, always provide a config UI for easy setup.

```javascript
ctx.registerConfigUI(htmlContent);
```

### 9. Test with Different Workflows

Test your plugin with:
- Different G-code files (small and large)
- Different units (metric and imperial)
- Error conditions (controller disconnected, invalid commands)
- Multiple simultaneous clients

### 10. Document Your Plugin

Include a README.md in your plugin directory explaining:
- What the plugin does
- Configuration options
- Example use cases
- Known limitations

---

## Troubleshooting

### Plugin Not Loading

1. Check manifest.json syntax (must be valid JSON)
2. Verify all required fields are present (`id`, `name`, `version`, `entry`)
3. Check plugin directory name matches manifest `id`
4. Look for errors in ncSender logs

### Settings Not Persisting

1. Ensure you're calling `ctx.setSettings()`, not reassigning `ctx.getSettings()`
2. Check file permissions in plugin directory
3. Verify JSON serialization of settings (no circular references)

### Dialog Not Closing

Use the message API to close dialogs:

```javascript
window.postMessage({type: 'close-plugin-dialog'}, '*');
```

### G-code Not Being Modified

1. Ensure you're returning the modified G-code/line from event handlers
2. Check that plugin is enabled and loaded
3. Verify event is registered correctly

### WebSocket Events Not Firing

1. Ensure controller is connected
2. Check event name is correct (`ws:cnc-data`, not `cnc-data`)
3. Verify handler is registered in `onLoad()`

---

## Additional Resources

### Plugin Examples

Look at these built-in plugins for reference:
- **com.ncsender.autodustboot** - Auto dustboot control during tool changes
- **com.ncsender.surfacing** - Surfacing and jointer G-code generators

### File Locations

- **Plugin directory**: `~/.ncSender/plugins/` (or platform equivalent)
- **Plugin settings**: `~/.ncSender/plugins/{pluginId}/config.json`
- **ncSender logs**: Check console output for `[PLUGIN:...]` messages

### API Endpoints

All plugin APIs are under `/api/plugins`:
- List: `GET /api/plugins`
- Settings: `GET/PUT /api/plugins/:pluginId/settings`
- Tools: `GET /api/plugins/tool-menu-items`

---

## Getting Help

If you need help developing plugins:

1. Check this documentation
2. Review example plugins in the source code
3. Open an issue on GitHub
4. Join the community discussion

---

**Happy Plugin Development!**
