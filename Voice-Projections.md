# Voice Projections

The **Voice Projections** module allows players or plugins to decouple a voice source from the physical player body, projecting sound from virtual anchors, security CCTV cameras, or drones.

---

## Core Capabilities

### 1. Directional Audio Anchors
* The player's microphone audio is routed to emanate from a specified `Location` or `Entity` in the world.
* Nearby listeners hear the voice coming directly from the anchor, complete with directional 3D stereo positioning.

### 2. Unilateral vs. Bilateral Modes
Projections support independent directional flags:
* `emitVoiceAtPlayer` (boolean): When `true`, speech from the player emanates from the anchor.
* `hearPlayerEnvironment` (boolean): When `true`, the player hears audio occurring around the anchor, acting as a remote acoustic surveillance feed.

### 3. Practical Applications
* **CCTV Surveillance**: Players viewing security cameras hear audio directly from the camera feed.
* **Drone Relays**: A flying drone entity projects announcements across a battlefield.
* **Astral / Spectator Projections**: Staff or game masters speak into a scene without exposing their physical player avatar.

---

## In-Game Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/projection create <name> [target]` | `dreamvoice.projection.create` | Creates a static projection point at current location or target. |
| `/projection attach <name> <target>` | `dreamvoice.projection.attach` | Binds projection dynamically to a moving entity. |
| `/projection remove <name>` | `dreamvoice.projection.remove` | Removes a projection anchor. |
| `/projection list` | `dreamvoice.projection.list` | Lists all active projections and parameters. |
| `/projection emit <name> <true\|false>`| `dreamvoice.projection.edit` | Toggles whether player voice emanates from anchor. |
| `/projection hear <name> <true\|false>`| `dreamvoice.projection.edit` | Toggles whether player hears the anchor's environment. |

---

## Java API & Integration

### Service Retrieval
```java
import fr.dreamin.dreamvoice.api.projection.service.VoiceProjectionService;
import fr.dreamin.dreamvoice.api.projection.model.VoiceProjection;
import org.bukkit.Bukkit;

VoiceProjectionService projectionService = Bukkit.getServicesManager().load(VoiceProjectionService.class);
```

### Creating Static & Entity Projections
```java
// Create a static projection anchor:
VoiceProjection staticProj = projectionService.createProjection(player.getUniqueId(), location);

// Create a projection attached to a drone or CCTV entity:
Entity drone = world.spawn(location, ArmorStand.class);
VoiceProjection droneProj = projectionService.createProjection(player.getUniqueId(), drone);

// Configure bilateral audio (speak from drone AND listen from drone):
droneProj.setEmitVoiceAtPlayer(true);
droneProj.setHearPlayerEnvironment(true);
```

### Removing Projections
```java
projectionService.removeProjection(player.getUniqueId());
```
