# 📜 Commands

CinematicTools includes two main command groups:

- **`/cinematic-client`** — For creating and configuring local cinematics.
- **`/cinematic-server`** — For running, managing, and syncing cinematics on the server, with support for NPC control.

---

## 🎬 `/cinematic-client` — Local Cinematic Commands

These commands are used to create and test cinematics on the client side.

### 🎯 Point Management

- `/cinematic-client add <x y z?>` — Adds a new point. If no coordinates are provided, uses the current player position.
- `/cinematic-client insert <index>` — Inserts a point at the given index.
- `/cinematic-client remove <index>` — Removes the point at the given index.
- `/cinematic-client clear` — Deletes all points in the cinematic.
- `/cinematic-client goto <index>` — Teleports to the exact position and rotation of a specific point.
- `/cinematic-client list` — Lists all defined points.

### 🎥 Playback & Control

- `/cinematic-client start <duration?> <loops?>` — Starts the cinematic with optional duration and loop count.
- `/cinematic-client stop` — Stops the cinematic.
- `/cinematic-client pause` — Pauses playback.
- `/cinematic-client resume` — Resumes playback.
- `/cinematic-client loops <amount>` — Sets how many times the cinematic will repeat.
- `/cinematic-client duration <time>` — Sets the total duration (e.g., `5s`, `10m`).

### ⚙️ Camera Modes & Behavior

- `/cinematic-client mode <default/outside>` — Changes the camera mode.
- `/cinematic-client smooth_start <true/false>` — Enables smooth transition at the start of the cinematic.
- `/cinematic-client spinning_fix <true/false>` — Fixes rotation bugs when transitioning between points. (Experimental)

### 🧮 Interpolation

- `/cinematic-client interpolation <type>` — Sets the interpolation type between points. Available types:
  - `linear`, `cosine`, `cubic`, `hermite`, `circular`, `invcular`
- `/cinematic-client show <type>` — Highlights all segments using the selected interpolation type.
- `/cinematic-client hide <type>` — Hides all segments using the selected interpolation type.

### 🧲 Following & Targeting

- `/cinematic-client follow <entity/player/pos/self/none> <target>` — Makes the camera follow an entity, player, position, self or nothing.
- `/cinematic-client target <entity/player/pos/self/none> <target>` — Controls what the camera looks at (direction).
- `/cinematic-client follow_center <x y z>` — Sets a position as the center point to follow.

### 🔧 Advanced Settings

- `/cinematic-client pos step <value>` — Sets position interpolation step granularity.
- `/cinematic-client yaw step <value>` — Sets yaw rotation granularity.
- `/cinematic-client pitch step <value>` — Sets pitch rotation granularity.
- `/cinematic-client set <x y z> <pitch> <yaw> <roll>` — Manually sets a point’s position and rotation.
- `/cinematic-client instert <position> <rotation> <roll>` — (⚠️ Experimental, behavior unclear)

### 💾 Save & Load

- `/cinematic-client save <path>` — Saves the cinematic with the given name.
- `/cinematic-client load <path>` — Loads a previously saved cinematic.

---

## 🌍 `/cinematic-server` — Server-Side Commands

These commands manage server-stored cinematics and allow synced playback and NPC control.

### 🗂️ Cinematic Management

- `/cinematic-server create <name>` — Creates a new server-side cinematic.
- `/cinematic-server list` — Lists all saved cinematics on the server.
- `/cinematic-server remove <name>` — Deletes a cinematic from the server.
- `/cinematic-server start <name> <players> <duration> <loops>` — Starts a cinematic for the given players.
- `/cinematic-server stop <players>` — Stops a cinematic for the specified players.
- `/cinematic-server pause <player>` — Pauses the cinematic for a player.
- `/cinematic-server resume` — Resumes paused cinematics.
- `/cinematic-server clear` — Clears temporary data (like current session cinematics).
- `/cinematic-server get <name>` — Retrieves specific settings from a cinematic (e.g., interpolation type, smooth start, etc.).

### 🧍 NPC System (💥 Important)

NPCs can be used as animated actors in your scenes.

- `/cinematic-server npc summon <name> <x y z> <yaw> <pitch>` — Summons a named NPC at a specific position.
- `/cinematic-server npc walk <name> <x y z>` — Makes the NPC walk to a location.
- `/cinematic-server npc run <name> <x y z>` — Makes the NPC run to a location.
- `/cinematic-server npc jump <name>` — Makes the NPC jump.
- `/cinematic-server npc animation <play/resume/stop> <animationName>` — Controls which animation the NPC plays.

---

## 📝 Notes

- `/cinematic-client` is **local** only — it doesn't sync with other players.
- `/cinematic-server` allows **multiplayer-synced** cinematics and remote NPC control.
- You can combine both to create, test, and deploy complex cinematic experiences.

---

## 🔗 See Also

- [NPCs System](./NPC)
- [FAQ](./FAQ)
- [Getting Started](./Getting-Started)
