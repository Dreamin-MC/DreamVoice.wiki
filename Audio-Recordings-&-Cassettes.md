# Audio Recordings & Cassettes

The **Recording** module captures live player audio, streams audio files and web URLs, and packages them into **Interactive Audio Cassette Items**.

---

## Zero-CPU Direct Opus Streaming

DreamVoice features **native Opus frame streaming (`OpusAudioPlayer`)**:
* Pre-recorded Opus frames from `.dv` binary files are streamed directly to Simple Voice Chat channels (`channel.send(opusData)`) at 10ms intervals.
* **Zero pure-Java re-encoding**: Eliminates CPU bottlenecks, buffer underruns, packet drops, and audio stuttering.
* **Faithful Timestamps**: Initial silences, inter-sentence pauses, and trailing silences are preserved with microsecond accuracy.

---

## Interactive Cassette Items

Cassette items are physical Minecraft items with persistent NBT data:
* **Right-Click to Play**: Players holding a cassette can right-click to hear the audio in their headset.
* **Speaker Playback**: Insert cassettes into 3D speakers via `/speaker play record <name> <recordId>`.
* **Audio Slicing**:
  * `/record slice <id> <start> <length>`: Extracts an exact timestamp range into a new cassette.
  * `/record slice-last <id> <seconds>`: Grabs the last N seconds of a conversation.

---

## Java API Usage

```java
VoiceRecordingService recService = DreamVoice.getService(VoiceRecordingService.class);

// Start recording a player:
VoiceRecording session = recService.startRecording(player.getUniqueId());

// Stop recording:
recService.stopRecording(session.getUuid());

// Create an interactive Cassette ItemStack:
ItemStack cassette = recService.createCassette(session);
player.getInventory().addItem(cassette);

// Play a recording directly to a player's headset:
recService.playRecordingTo(voiceConnection, session);
```
