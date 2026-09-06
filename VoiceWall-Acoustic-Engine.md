# VoiceWall Acoustic Engine

The **VoiceWall Acoustic Engine** calculates realistic sound occlusion, material attenuation, and aperture diffraction in real time between speaking and listening players.

---

## Acoustic Physics & Raycasting

When a player speaks, DreamVoice evaluates the acoustic path between the speaker's vocal tract and the listener's ears:

```text
Speaker (Mouth) ───[ Raycast Line-of-Sight ]───> Listener (Ears)
                          │
                   (Solid Wall Encountered)
                          │
                          ├──> Tier 1: Material Attenuation (dB accumulation)
                          └──> Tier 2: Aperture Diffraction (bypassing doors/windows)
```

### 1. Direct Line-of-Sight (LOS)
The engine casts precise spatial rays between head positions. If blocks intersect the path:
* In `REALISTIC` mode: The attenuation of each block is accumulated based on material categories and thickness.
* In `STRICT_BLOCK` mode: Any solid block instantly marks direct path as soundproof, handing over to diffraction.

### 2. Aperture Diffraction
If direct line of sight is obstructed, the diffraction system casts secondary lateral rays to find adjacent openings (such as open or closed doors, windows, and corridors).
* Sound bends around the obstacle with an attenuation penalty (`doorLoss` or `openAirLoss`).
* If a valid diffraction path is found within `maxPathDistance`, the listener hears the audio realistically emanating from the aperture direction.

### 3. Atmospheric Air Damping
Over longer distances, air absorbs high-frequency sound energy faster than low-frequency rumble. When `enableAirDamping` is active, distant audio sounds naturally warmer and muffled rather than simply quieter.

---

## In-Game Visual Debugger

Administrators and developers can inspect the acoustic engine in real time using `/voicewall debug`.

### Particle Visualization
* **Green Particles**: Clear line of sight; sound passes unobstructed through air.
* **Yellow Particles**: Diffracted acoustic path bending through a door, window, or corridor.
* **Red Particles**: Obstructed ray hitting an impassable solid block or soundproof threshold.

### Action Bar Diagnostics HUD
When speaking or listening with debug active, the Action Bar displays:
```text
VoiceWall | -6.0dB (50%) | [HEARD]
```
* **Loss in dB**: Total calculated acoustic attenuation along the best path.
* **Volume Percentage**: Linear multiplier applied to the Opus audio packet.
* **Status Flag**: `[HEARD]` if audible, or `[SILENT]` if blocked by the soundproof threshold.

---

## Java API & Integration

### Service Retrieval
Obtain the `VoiceWallService` instance via Bukkit's `ServicesManager` or `DreamAPI`:

```java
import fr.dreamin.dreamvoice.api.wall.service.VoiceWallService;
import fr.dreamin.dreamvoice.api.wall.model.VoiceWallMode;
import org.bukkit.Bukkit;

// Standard Bukkit retrieval:
VoiceWallService voiceWall = Bukkit.getServicesManager().load(VoiceWallService.class);

// Or via DreamAPI:
// VoiceWallService voiceWall = DreamAPI.getAPI().getService(VoiceWallService.class);
```

### Dynamic Mode Switching
Toggle the acoustic mode during minigame phase transitions:

```java
// Switch to 100% soundproof investigation mode when trial starts:
voiceWall.setMode(VoiceWallMode.STRICT_BLOCK);

// Enable high-frequency air damping:
voiceWall.setAirDampingEnabled(true);
```

### Enabling Debug HUD Programmatically
Enable acoustic diagnostics for a moderator or tester:

```java
Player player = Bukkit.getPlayer("Admin");
if (player != null) {
    voiceWall.setDebugPlayer(player.getUniqueId(), true);
}
```

### Packet Interception
Developers building custom sound routing can call `processEntitySoundPacket` directly:

```java
voiceWall.processEntitySoundPacket(event, vSender, vReceiver, receiverConnection);
```
