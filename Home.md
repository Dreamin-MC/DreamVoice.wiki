# DreamVoice Documentation

**DreamVoice** is a modular voice and acoustics engine designed for **Paper / Purpur 26.1.2+** and **Simple Voice Chat (SVC) 2.6.20+**. It extends voice capabilities beyond proximity chat with realistic sound occlusion, physical audio cassettes, spatial speakers, wiretaps, radios, and DSP voice filters.

---

## Key Features

* **VoiceWall Acoustic Engine**: Real-time sound occlusion through walls, aperture diffraction around doors, and high-frequency air damping over distance.
* **3D Spatial Speakers**: Dual-channel speakers (live voice relay and background music/SFX simultaneously) with static placement or dynamic entity attachment.
* **Voice Projections**: Decouple the player's voice origin to project from virtual anchors, security CCTV cameras, or drones, with unilateral or bilateral audio.
* **Wiretaps & Surveillance**: Place hidden listening bugs on blocks or entities, eavesdrop across infinite distance, and record conversations directly to physical cassette items.
* **Radios & Transmitters**: Frequency-based walkie-talkies with analog band-pass filters, push-to-talk mic clicks, and directional transmitters.
* **Audio Recordings & Cassettes**: Zero-CPU direct Opus streaming (`OpusAudioPlayer`) saving 100% of transcoding CPU, interactive cassette items with NBT metadata, and precise timeline slicing.
* **DSP Voice Filters**: Real-time 16-bit 48kHz PCM audio processing featuring pitch shifting, vocoder robot voice, telephone simulation, and anonymity disguise.
* **Extensible Java API**: Complete Bukkit ServicesManager integration for all modules to automate minigames, roleplay servers, or custom plugins.

---

## Quick Start Guide

### 1. Requirements
* Minecraft Server running **Paper**, **Purpur**, or compatible fork (version 26.1.2 or higher).
* Java 25 or higher.
* [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) (v2.6.20+).
* Optional: [DreamAPI](https://github.com/Dreamin-MC/DreamAPI) if used in the Dreamin ecosystem.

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

---

## Documentation Directory

| Section | Description |
| :--- | :--- |
| **[Commands & Permissions](Commands-&-Permissions)** | Full command syntax, argument breakdown, and permission nodes. |
| **[Configuration Guide](Configuration-Guide)** | Annotated `config.json`, attenuation physics, and performance presets. |
| **[VoiceWall Acoustic Engine](VoiceWall-Acoustic-Engine)** | Sound occlusion modes, aperture diffraction, and Action Bar diagnostics. |
| **[3D Spatial Speakers](3D-Spatial-Speakers)** | Dual-channel playback, entity tracking, and bulk operations. |
| **[Voice Projections](Voice-Projections)** | Remote voice anchors, CCTV relays, and bilateral listening. |
| **[Wiretaps & Surveillance](Wiretaps-&-Bugs)** | Covert bugs, entity surveillance, and live cassette recording. |
| **[Radios & Transmitters](Radios-&-Transmitters)** | Multi-user frequencies, analog filters, and directional transmitters. |
| **[Recordings & Cassettes](Audio-Recordings-&-Cassettes)** | Direct Opus streaming, `.dv` format, item persistence, and slicing. |
| **[DSP Voice Filters](DSP-Voice-Filters)** | Real-time PCM filters, built-in catalog, and custom filter creation. |
| **[Developer API Guide](Developer-API)** | JitPack and GitHub Packages setup, service locator, and dependency guide. |
| **[Events & Hooks Reference](Events-&-Hooks)** | Complete catalog of 26 custom Bukkit events with code examples. |
| **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Common configuration pitfalls, audio fixes, and networking tips. |
