# Signal System Documentation

A Lua signal system implementation using a class-based pattern. This system allows creating signals, connecting callback functions, triggering events, and managing connections.

## Dependencies
- Requires a class library (e.g., `middleclass`) for OOP functionality.

## Classes Overview

### 1. `SignalSystem`
Main controller for creating and managing signals.

### 2. `Signal`
Represents an individual signal that can be fired/triggered.

### 3. `SignalConnection`
Represents a connection between a signal and a callback function.

---

## `SignalSystem` Class

### Overview
Manages all signals and provides UUID generation for connection hashes.

### Methods

#### `SignalSystem:initialize()`
- **Description**: Constructor. Initializes the signal system.
- **Internal State**:
  - `_signals`: Table of registered signals.

#### `SignalSystem:print()`
- **Description**: Prints all registered signals (debugging purposes).

#### `SignalSystem:newSignal(signalName)`
- **Description**: Creates a new signal.
- **Parameters**:
  - `signalName` (string): Unique identifier for the signal.
- **Returns**: New `Signal` instance.
- **Throws**:
  - Error if signal name already exists.

#### `SignalSystem:getSignal(signalName)`
- **Description**: Retrieves an existing signal.
- **Parameters**:
  - `signalName` (string): Name of the signal to retrieve.
- **Returns**: Existing `Signal` instance.
- **Throws**:
  - Error if signal does not exist.

#### `SignalSystem:uuid(randomFunction)`
- **Description**: Generates a UUID (used for connection hashes).
- **Parameters**:
  - `randomFunction`: Function to generate random values (e.g., `math.random`).
- **Returns**: UUID string (format: `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`).

#### `SignalSystem:newHash(randomFunction)`
- **Description**: Generates an 8-character hash from a UUID.
- **Parameters**:
  - `randomFunction`: Function to generate random values.
- **Returns**: 8-character hash string.

---

## `Signal` Class

### Overview
Represents an event that can be triggered, notifying all connected callbacks.

### Methods

#### `Signal:initialize(signalSystem, signalName)`
- **Description**: Constructor.
- **Parameters**:
  - `signalSystem` (SignalSystem): Parent signal system.
  - `signalName` (string): Unique name for the signal.
- **Internal State**:
  - `connections`: Table of active `SignalConnection` objects.

#### `Signal:fire(...)`
- **Description**: Triggers all connected callbacks.
- **Parameters**:
  - `...`: Arguments passed to callbacks.
- **Behavior**:
  - Iterates through all connections and invokes their callbacks.

#### `Signal:connect(callback)`
- **Description**: Creates a new connection to a callback.
- **Parameters**:
  - `callback` (function): Function to execute when the signal fires.
- **Returns**: New `SignalConnection` instance.

#### `Signal:disconnectAll()`
- **Description**: Disconnects all active connections for this signal.

#### `Signal:destroy()`
- **Description**: Removes the signal from the parent system and cleans up connections.

---

## `SignalConnection` Class

### Overview
Represents a single connection between a signal and a callback.

### Methods

#### `SignalConnection:initialize(signalSystem, signal, connectionHash, callback)`
- **Description**: Constructor.
- **Parameters**:
  - `signalSystem` (SignalSystem): Parent signal system.
  - `signal` (Signal): Associated signal.
  - `connectionHash` (string): Unique identifier for the connection.
  - `callback` (function): Function to execute.

#### `SignalConnection:disconnect()`
- **Description**: Removes the connection from its parent signal.

---

## Usage Example

```lua
local SignalSystem = require("path/to/signal_system")

-- Initialize signal system
local signalSystem = SignalSystem:new()

-- Create a new signal
local playerHitSignal = signalSystem:newSignal("player_hit")

-- Connect a callback
local connection = playerHitSignal:connect(function(damage, source)
  print(string.format("Player took %d damage from %s!", damage, source))
end)

-- Fire the signal
playerHitSignal:fire(10, "enemy_bullet")  -- Output: "Player took 10 damage from enemy_bullet!"

-- Disconnect a single connection
connection:disconnect()

-- Disconnect all connections
playerHitSignal:disconnectAll()

-- Destroy the signal
playerHitSignal:destroy()