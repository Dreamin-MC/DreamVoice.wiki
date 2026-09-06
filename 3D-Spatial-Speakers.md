# 3D Spatial Speakers

The **Speakers** module places 3D locational audio speakers in the Minecraft world, at fixed coordinates or dynamically attached to any Bukkit Entity (NPCs, armor stands, vehicles, drones, players).

---

## Key Features

* **3D Positional Audio**: Sounds are positioned precisely at the speaker coordinates using Simple Voice Chat's `LocationalAudioChannel`.
* **Independent Dual Channels**:
  * **Voice Channel**: Relays live microphone speech from authorized players.
  * **Speaker Channel**: Plays background music, local audio files, web streams, or voice cassettes. Both channels can play simultaneously without cutting each other off.
* **Acoustic Integration**: Audio emitted from speakers respects VoiceWall block attenuation and door diffraction.
* **Self-Echo Prevention**: The speaker who is broadcasting is excluded from receiving their own speaker output, preventing comb-filtering and latency echo.
* **Bulk Operations (`all`)**: Broadcast audio, adjust modes, or link players across all active speakers at once.
* **Persistence**: Automatically saved in `plugins/DreamVoice/data/speakers.json`.

---

## Access Modes

* `GLOBAL`: Any player who speaks in voice chat is broadcast through the speaker.
* `RESTRICTED`: Only authorized players linked via `/speaker link <name> <player>` can broadcast through the speaker.

---

## Java API Usage

```java
VoiceSpeakerService speakerService = DreamVoice.getService(VoiceSpeakerService.class);

// 1. Build a speaker using the fluent builder:
Speaker speaker = Speaker.builder()
    .uuid(UUID.randomUUID())
    .name("courtroom_speaker")
    .location(location)
    .distance(24.0f)
    .mode(SpeakerMode.RESTRICTED)
    .build();

speakerService.register(speaker);

// 2. Authorize a player to speak:
speaker.linkSpeaker(player.getUniqueId());

// 3. Play a voice recording with looping:
speakerService.playRecording(speaker, recording, true);

// 4. Attach to a moving entity:
speaker.setTargetEntity(droneEntity);
```
