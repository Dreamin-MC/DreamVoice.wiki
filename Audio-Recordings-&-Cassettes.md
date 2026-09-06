# Audio Recordings & Cassettes

The **Audio Recordings & Cassettes** module provides live audio capture, physical playable Cassette items, timeline preservation, audio slicing, and high-performance direct Opus streaming.

---

## Performance: Zero-CPU Opus Streaming (`OpusAudioPlayer`)

Standard audio playback engines decode Opus to PCM, re-encode PCM back to Opus via pure-Java encoders (like Concentus), consuming heavy CPU cycles.

DreamVoice utilizes **direct Opus frame streaming**:
* Recorded Opus frames are stored in raw binary `.dv` format with pre-encoded packet headers.
* Playback streams directly to Simple Voice Chat client connections without transcoding.
* **Result**: Negligible CPU footprint, allowing dozens of simultaneous audio streams without lag.

---

## Interactive Physical Cassette Items

Recordings can be materialized into physical Minecraft items:
* Persistent NBT stores the recording UUID, duration, and author.
* **Right-Click**: Plays the recording directly into the player's personal headphones.
* **Jukebox / Speaker Loading**: Insert into a speaker to broadcast across a room.

---

## In-Game Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/record start <name>` | `dreamvoice.record.manage` | Starts a live voice recording session. |
| `/record stop <name>` | `dreamvoice.record.manage` | Stops active recording session and saves `.dv` file. |
| `/record cassette <name>` | `dreamvoice.record.cassette` | Generates a physical playable Cassette item. |
| `/record play <name>` | `dreamvoice.record.play` | Plays recording directly to your headphones. |
| `/record slice <source> <new> <offset_ms> <duration_ms>` | `dreamvoice.record.slice` | Slices a specific segment from a recording. |
| `/record slice-last <source> <new> <seconds>` | `dreamvoice.record.slice` | Extracts the final N seconds from a recording. |

---

## Java API & Integration

### Service Retrieval
```java
import fr.dreamin.dreamvoice.api.recording.service.VoiceRecordingService;
import fr.dreamin.dreamvoice.api.recording.model.VoiceRecording;
import org.bukkit.inventory.ItemStack;
import org.bukkit.Bukkit;

VoiceRecordingService recordingService = Bukkit.getServicesManager().load(VoiceRecordingService.class);
```

### Starting & Stopping Live Recordings
```java
// Start recording a player or speaker:
VoiceRecording recording = recordingService.startRecording(speakerUuid);

// Stop recording:
recordingService.stopRecording(speakerUuid);
```

### Generating Physical Cassette Items
```java
// Create a physical interactive Cassette ItemStack:
ItemStack cassette = recordingService.createCassette(recording);
player.getInventory().addItem(cassette);
```

### Audio Slicing (Extracting Highlights)
```java
// Extract the last 15 seconds (e.g. 911 emergency call buffer):
VoiceRecording last15Seconds = recordingService.sliceLastRecording(
    recording.getUuid(), 
    Duration.ofSeconds(15)
);
```

### Asynchronous File / Web Conversion
```java
// Asynchronously convert an audio file:
recordingService.createRecordingFromFile(new File("sound.wav"), "Alert_Track")
    .thenAccept(rec -> {
        getLogger().info("Converted audio recording: " + rec.getUuid());
    });
```
