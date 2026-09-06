# VoiceWall Acoustic Engine

The **VoiceWall** module is a real-time spatial acoustic engine. It computes sound occlusion through solid blocks, diffraction around obstacles and doorways, distance air absorption, and live visual diagnostics.

---

## Occlusion Modes

Configured via `config.json` or `/voicewall mode <mode>`:

| Mode | Behavior | Recommended For |
|---|---|---|
| `STRICT_BLOCK` | **100% Soundproof Walls**. If a solid wall separates players without an open air pathway/doorway, sound is fully cut off (0 volume). If an opening exists, sound is attenuated via diffraction. | Investigation minigames (Danganronpa, Murder Mystery), private rooms, prison cells |
| `REALISTIC` | **Material Attenuation**. Sound is gradually muffled based on block thickness and material properties (glass, wood, stone, metal). | Realistic survival, immersive roleplay servers |
| `OFF` | **Disabled**. Vanilla Simple Voice Chat behavior (no wall calculations). | Debugging and testing |

---

## Configuration (`config.json`)

```json
{
  "distance": 16.0,
  "voiceWall": {
    "enabled": true,
    "distance": 16.0,
    "mode": "REALISTIC",
    "airDamping": true,
    "globalMultiplier": 1.0,
    "defaultAttenuation": 15.0,
    "categories": {
      "glass": 6.0,
      "wood": 10.0,
      "foliage": 3.0,
      "earth": 8.0,
      "wool": 18.0,
      "water": 20.0,
      "stone": 25.0,
      "metal": 35.0
    },
    "overrides": {
      "BEDROCK": 100.0,
      "BARRIER": 100.0,
      "IRON_DOOR": 30.0,
      "IRON_TRAPDOOR": 25.0,
      "OAK_DOOR": 10.0
    },
    "diffraction": {
      "enabled": true,
      "maxBypassWidth": 2.5,
      "maxBypassHeight": 2.5,
      "maxPathDistance": 14.0,
      "diffractionLossDb": 4.0,
      "lossPerMeter": 1.2
    }
  }
}
```

### Key Properties

* `voiceWall.distance`: Maximum acoustic voice distance in blocks (falls back to root `distance` if omitted).
* `categories`: Automatic material categories based on block properties (eliminates configuring hundreds of individual IDs).
* `overrides`: High-priority explicit block overrides (e.g. Bedrock = 100.0 dB for complete soundproofing).
* `diffraction`: Acoustic aperture pathfinding. Sound finding an open door or corner is attenuated by `diffractionLossDb + (extraDistance * lossPerMeter)`.
* `airDamping`: Progressive high-frequency roll-off across distances greater than 5 meters.

---

## Real-Time Visual Debug (`/voicewall debug`)

Running `/voicewall debug [player]` activates:
1. **Particle Trails**: Shows exact raycast trajectories between players:
   * **Green**: Direct line-of-sight in open air.
   * **Yellow**: Diffracted sound bending around corners or through open doors.
   * **Red**: Occluded / attenuated through solid obstacles.
2. **Action Bar HUD**: Displays real-time audio statistics:
   * **Target Player**: Name of the closest player within voice range.
   * **State & dB Loss**: Direct (`0.0 dB`), Diffracted (`-6.0 dB`), Attenuated, or Blocked.
   * **RMS Levels**: Raw mic signal strength vs post-DSP output and audibility indicator (`[HEARD]` vs `[SILENT]`).

---

## Java API Usage

```java
VoiceWallService wallService = DreamVoice.getService(VoiceWallService.class);

// Check if VoiceWall is active
boolean enabled = wallService.isEnable();

// Set operating mode
wallService.setMode(VoiceWallMode.STRICT_BLOCK);

// Toggle air damping
wallService.setAirDampingEnabled(true);

// Toggle visual debugging for a player
boolean active = wallService.toggleDebugPlayer(player);
```
