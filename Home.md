# DreamVoice Documentation

**DreamVoice** is a modular voice and acoustics engine designed for **Paper / Purpur 26.1.2+** and **Simple Voice Chat (SVC) 2.6.20+**. It extends voice capabilities beyond proximity chat with realistic sound occlusion, soundproof rooms, physical audio cassettes, spatial speakers, wiretaps, walkie-talkies, speech-to-text with keyword spotting, and file-first DSP voice filters.

---

## Key Features

* **VoiceWall Acoustic Engine**: Real-time sound occlusion through walls, aperture diffraction around doors, and high-frequency air damping over distance.
* **Acoustic Rooms & Soundproofing**: Define soundproof zones and acoustic presets (`Cuboid`) with isolation percentages, spatial reverberation, and automatic room voice filters.
* **3D Spatial Speakers**: Dual-channel speakers (live voice relay and background music/SFX simultaneously) with static placement or dynamic entity attachment.
* **Voice Projections**: Decouple the player's voice origin to project from virtual anchors, security CCTV cameras, or drones, with unilateral or bilateral audio.
* **Wiretaps & Surveillance**: Place hidden listening bugs on blocks or entities, eavesdrop across infinite distance, and record conversations directly to physical cassette items.
* **Radios & Transmitters**: Frequency-based walkie-talkies with analog band-pass filters, push-to-talk mic clicks, and directional transmitters.
* **Audio Recordings & Cassettes**: Zero-CPU direct Opus streaming (`OpusAudioPlayer`) saving 100% transcoding CPU, interactive cassette items with NBT metadata, MP3/OGG/WAV audio export, and precise timeline slicing.
* **DSP Voice Filters & File-First Pipeline**: 13 built-in filters with hot-reloading from `modules/filter/filters/`, declarative `.yml`/`.json` DSP graphs, and live `.java` compilation via JDK `JavaCompiler`.
* **Speech-to-Text & Realtime Keyword Spotting (KWS)**: On-the-fly speech keyword detection powered by Vosk constrained grammar, interactive cassette transcription stations generating written books, and FastAPI / faster-whisper sidecar integration.
* **DreamAPI Integration**: Native localization via `LangService` (automatic player locale resolution) and `VoiceItemHandler` for custom item action bindings.
* **Modular Storage & Hot Migration**: Clean per-module directory structure (`modules/<module>/`) with independent auto-save intervals and zero-loss hot migration on startup.

---

## Quick Start Guide

### 1. Requirements
* Minecraft Server running **Paper**, **Purpur**, or compatible fork (version 26.1.2 or higher).
* Java 25 or higher.
* [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) (v2.6.20+).
* Optional: [DreamAPI](https://github.com/Dreamin-MC/DreamAPI) for rich localization and item handler bindings.

### 2. Installation
1. Place `DreamVoice.jar` into your server's `plugins/` folder.
2. Ensure `voicechat` is installed and properly configured with its UDP port open.
3. Start or restart the server.
4. Verify loading in the server console:
   ```text
   [DreamVoice] Enabling DreamVoice v2.0.0
   [DreamVoice] Simple Voice Chat compatibility layer initialized.
   ```

### 3. First Verification in Game
* Verify status: `/dv status`
* Test wall acoustics: Stand behind a wall with another player and run `/voicewall debug` to inspect real-time raycasting and Action Bar diagnostics.
* Test speech models: Run `/voice speech models` and download an offline model via `/voice speech download fr` or `/voice speech download en`.

---

## Documentation Directory

| Section | Description |
| :--- | :--- |
| **[Commands & Permissions](Commands-&-Permissions)** | Full command syntax, argument breakdown, and permission nodes. |
| **[Configuration Guide](Configuration-Guide)** | Modular storage architecture, acoustic physics parameters, and persistence settings. |
| **[VoiceWall Acoustic Engine](VoiceWall-Acoustic-Engine)** | Sound occlusion modes, aperture diffraction, and Action Bar diagnostics. |
| **[Acoustic Rooms & Soundproofing](Acoustic-Rooms)** | Cuboid acoustic zones, soundproof presets, reverberation, and automatic room filter stacking. |
| **[3D Spatial Speakers](3D-Spatial-Speakers)** | Dual-channel playback, entity tracking, and bulk operations. |
| **[Voice Projections](Voice-Projections)** | Remote voice anchors, CCTV relays, and bilateral listening. |
| **[Wiretaps & Surveillance](Wiretaps-&-Bugs)** | Covert bugs, entity surveillance, and live cassette recording. |
| **[Radios & Transmitters](Radios-&-Transmitters)** | Multi-user frequencies, analog filters, and directional transmitters. |
| **[Recordings & Cassettes](Audio-Recordings-&-Cassettes)** | Direct Opus streaming, `.dv` format, audio export (MP3/OGG/WAV), and interactive cassette items. |
| **[DSP Voice Filters](DSP-Voice-Filters)** | File-first filters (`.yml`, `.json`, `.java`), exporter engine, and DSP pipeline nodes. |
| **[Speech & Keyword Spotting](Speech-to-Text-&-Keyword-Spotting)** | Realtime Vosk KWS, constrained grammar, transcription stations, and Whisper sidecar. |
| **[Developer API Guide](Developer-API)** | JitPack and GitHub Packages setup, services registry, and `VoiceItemHandler`. |
| **[Events & Hooks Reference](Events-&-Hooks)** | Complete catalog of custom Bukkit events with code examples. |
| **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Common configuration pitfalls, audio fixes, and networking tips. |
