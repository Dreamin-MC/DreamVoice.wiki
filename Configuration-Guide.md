# Configuration Guide

DreamVoice is configured via `plugins/DreamVoice/config.json`. This page details the schema, acoustic physics parameters, material classification, and ready-to-use presets.

---

## Full `config.json` Schema

```json
{
  "distance": 16.0,
  "sounds": {},
  "voiceWall": {
    "enabled": true,
    "mode": "REALISTIC",
    "distance": 16.0,
    "lossPerMeter": 0.8,
    "soundProofThreshold": 60.0,
    "enableAirDamping": true,
    "debug": false,
    "diffraction": {
      "enabled": true,
      "maxBypassWidth": 2.5,
      "maxPathDistance": 12.0,
      "doorLoss": 6.0,
      "openAirLoss": 1.5
    },
    "materialAttenuation": {
      "LEAVES": 1.5,
      "GLASS": 4.0,
      "WOOD": 12.0,
      "DIRT": 14.0,
      "WOOL": 18.0,
      "STONE": 25.0,
      "METAL": 35.0,
      "OBSIDIAN": 45.0,
      "BEDROCK": 100.0
    },
    "materialOverrides": {
      "OAK_DOOR": 6.0,
      "IRON_DOOR": 15.0,
      "GLASS_PANE": 2.5
    }
  }
}
```

---

## Property Explanations

### Root Properties
* `distance` (float): Global fallback proximity distance in blocks if not overridden by module-specific settings. Default: `16.0`.

### `voiceWall` Properties
* `enabled` (boolean): Master switch for the VoiceWall acoustic occlusion engine. Default: `true`.
* `mode` (string): Occlusion calculation mode:
  * `REALISTIC`: Attenuation is calculated progressively based on block thickness and materials. Muffled audio can bleed through thin walls.
  * `STRICT_BLOCK`: Any solid, non-passable block in the direct Line-Of-Sight (LOS) completely cuts off direct sound (`100% soundproof`), forcing sound to travel strictly via aperture diffraction (openings/doors).
* `distance` (float): The maximum acoustic evaluation radius for VoiceWall. When set, this overrides the root `distance`. Default: `16.0`.
* `lossPerMeter` (float): Additional attenuation in decibels (dB) per meter traveled through solid blocks. Default: `0.8`.
* `soundProofThreshold` (float): The total accumulated decibel loss at which audio becomes 100% inaudible (volume multiplier = `0.0`). Default: `60.0`.
* `enableAirDamping` (boolean): Simulates atmospheric absorption of high audio frequencies over distance. Default: `true`.
* `debug` (boolean): Enables verbose acoustic raycasting logs in the server console. Default: `false`.

### `diffraction` Properties
Aperture diffraction calculates sound bending around doorways and open windows when direct LOS is obstructed:
* `enabled` (boolean): Enables multi-ray aperture pathfinding. Default: `true`.
* `maxBypassWidth` (float): Maximum lateral distance in blocks from the direct ray to scan for openings (doors, corridors). Default: `2.5`.
* `maxPathDistance` (float): Maximum total path length allowed for a diffracted acoustic ray. Default: `12.0`.
* `doorLoss` (float): Attenuation penalty in dB applied when sound diffracts through a closed door opening. Default: `6.0`.
* `openAirLoss` (float): Attenuation penalty in dB per meter of path deviation through open air apertures. Default: `1.5`.

---

## Material Physics & Categories

DreamVoice uses smart material categorization to classify all 800+ Minecraft block types into physics buckets:

| Category | Typical Attenuation (dB/block) | Example Materials | Physical Acoustic Property |
| :--- | :--- | :--- | :--- |
| `LEAVES` | 1.5 dB | All foliage, vines, grass | Minimal acoustic scattering; sound passes easily. |
| `GLASS` | 4.0 dB | Glass blocks, tinted glass | High-frequency reflection with moderate transmission. |
| `WOOD` | 12.0 dB | Planks, logs, fences, doors | Moderate dampening; loud shouts bleed through thin walls. |
| `DIRT` | 14.0 dB | Dirt, mud, clay, gravel | Low acoustic resonance; dense mass damping. |
| `WOOL` | 18.0 dB | Carpets, wool blocks | High acoustic absorption coefficient; suppresses reflections. |
| `STONE` | 25.0 dB | Stone, cobblestone, deepslate | Heavy mass; two layers guarantee near-complete sound cutoff. |
| `METAL` | 35.0 dB | Iron blocks, copper, anvils | Severe reflection and mass block; almost total sound blockage. |
| `OBSIDIAN`| 45.0 dB | Obsidian, crying obsidian | Extreme density; single block blocks normal conversation. |
| `BEDROCK` | 100.0 dB | Bedrock | Absolute acoustic cutoff under all modes. |

---

## Production Presets

### Preset 1: Investigation & Murder Mystery (e.g. Danganronpa)
* **Goal**: Closed rooms are strictly soundproof. No player can eavesdrop through a solid wall, but conversations can be heard if standing near a closed or open door.
```json
{
  "distance": 16.0,
  "voiceWall": {
    "enabled": true,
    "mode": "STRICT_BLOCK",
    "distance": 16.0,
    "soundProofThreshold": 50.0,
    "diffraction": {
      "enabled": true,
      "maxBypassWidth": 3.0,
      "maxPathDistance": 14.0,
      "doorLoss": 6.0
    }
  }
}
```

### Preset 2: Realistic Roleplay (SMP / City RP)
* **Goal**: Thin wooden walls allow muffled voices to pass through. Heavy stone walls require screaming to be heard faintly.
```json
{
  "distance": 20.0,
  "voiceWall": {
    "enabled": true,
    "mode": "REALISTIC",
    "distance": 20.0,
    "lossPerMeter": 1.0,
    "soundProofThreshold": 65.0,
    "diffraction": {
      "enabled": true,
      "maxBypassWidth": 2.5,
      "maxPathDistance": 16.0,
      "doorLoss": 8.0
    }
  }
}
```

### Preset 3: High-Performance (Large Player Count)
* **Goal**: Minimizes raycast iterations for servers with 50+ concurrent players in close quarters.
```json
{
  "distance": 14.0,
  "voiceWall": {
    "enabled": true,
    "mode": "STRICT_BLOCK",
    "distance": 14.0,
    "soundProofThreshold": 45.0,
    "diffraction": {
      "enabled": true,
      "maxBypassWidth": 1.8,
      "maxPathDistance": 8.0,
      "doorLoss": 10.0
    }
  }
}
```
