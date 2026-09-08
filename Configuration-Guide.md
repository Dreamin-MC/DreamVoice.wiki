# Configuration Guide

Starting with DreamVoice 2.0.0, the configuration architecture transitioned from a monolithic layout to an isolated, **modular per-module directory structure** under `plugins/DreamVoice/modules/`.

---

## Directory Architecture Overview

```text
plugins/DreamVoice/
├── config.json                     # Root master module switches
├── lang/
│   └── lang-dreamvoice.json        # Localization strings (DreamAPI LangService)
├── sounds/                         # Shared audio library (.wav, .mp3) for speakers & radios
└── modules/
    ├── wall/
    │   └── config.json             # Acoustic occlusion & diffraction physics
    ├── room/
    │   ├── config.json             # Acoustic room presets & persistence settings
    │   └── data.json               # Active Cuboid zones & bounds
    ├── speaker/
    │   ├── config.json             # Persistence & auto-save settings
    │   └── data.json               # 3D spatial speakers data
    ├── radio/
    │   ├── config.json             # Persistence & auto-save settings
    │   └── data.json               # Radio frequency channels
    ├── wiretap/
    │   ├── config.json             # Persistence & auto-save settings
    │   └── data.json               # Covert listening bugs
    ├── projection/
    │   ├── config.json             # Persistence & auto-save settings
    │   └── data.json               # Voice projection anchors
    ├── transmitter/
    │   ├── config.json             # Persistence & auto-save settings
    │   └── data.json               # Voice transmitters
    ├── record/
    │   ├── config.json             # Persistence settings
    │   ├── recordings/             # Captured raw audio (.dv)
    │   └── exports/                # Exported audio files (.mp3, .ogg, .wav)
    ├── filter/
    │   └── filters/                # Dynamic filter files (.yml, .json, .java)
    └── speech/
        ├── config.json             # Speech-to-text, stations & sidecar settings
        ├── keywords.json           # Realtime keyword spotting definitions
        └── models/                 # Offline Vosk models (downloaded or custom)
```

---

## 1. Root `config.json`

The root configuration file is dedicated exclusively to enabling or disabling modules on startup:

```json
{
  "modules": {
    "wall": true,
    "speaker": true,
    "record": true,
    "radio": true,
    "wiretap": true,
    "projection": true,
    "transmitter": true,
    "room": true,
    "filter": true,
    "speech": true
  }
}
```

---

## 2. Common Persistence Block

Every persistent module (`speaker`, `radio`, `wiretap`, `projection`, `transmitter`, `room`, `record`) contains an asynchronous persistence section in its respective `modules/<module>/config.json`:

```json
{
  "persistence": {
    "saveOnStop": true,
    "autoSave": true,
    "autoSaveIntervalSeconds": 300
  }
}
```

* `saveOnStop` (boolean): When `true`, automatically flushes runtime data to disk during server shutdown (`onDreamDisable`). Default: `true`.
* `autoSave` (boolean): Enables periodic background saving. Default: `true`.
* `autoSaveIntervalSeconds` (long): Interval in seconds between asynchronous disk flushes. Default: `300` (5 minutes).

---

## 3. VoiceWall Configuration (`modules/wall/config.json`)

Controls real-time sound occlusion, aperture diffraction, and material dampening:

```json
{
  "enabled": true,
  "distance": 16.0,
  "mode": "REALISTIC",
  "airDamping": true,
  "globalMultiplier": 1.0,
  "defaultAttenuation": 15.0,
  "categories": {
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
  "overrides": {
    "OAK_DOOR": 6.0,
    "IRON_DOOR": 15.0,
    "GLASS_PANE": 2.5
  },
  "diffraction": {
    "enabled": true,
    "maxBypassWidth": 2.5,
    "maxPathDistance": 12.0,
    "doorLoss": 6.0,
    "openAirLoss": 1.5
  }
}
```

### Property Explanations
* `enabled` (boolean): Master switch for the VoiceWall acoustic engine. Default: `true`.
* `distance` (double): Maximum evaluation radius in blocks. Default: `16.0`.
* `mode` (string):
  * `REALISTIC`: Progressive dB attenuation calculated by raycasting through solid block materials.
  * `STRICT_BLOCK`: Any solid, non-passable block completely cuts off direct sound (`100% soundproof`), forcing sound to travel strictly via aperture diffraction (openings/doors).
  * `OFF`: Vanilla Simple Voice Chat behavior (no wall dampening).
* `airDamping` (boolean): Simulates high-frequency atmospheric sound dissipation over distance. Default: `true`.
* `globalMultiplier` (double): Master scale factor for all attenuation calculations. Default: `1.0`.
* `defaultAttenuation` (double): Default dB loss per block if material is uncategorized. Default: `15.0`.

---

## 4. Material Physics & Categories

DreamVoice classifies all 800+ Minecraft block types into physics buckets:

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

## 5. Production Presets (modules/wall/config.json)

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
