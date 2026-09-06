# Developer API Guide

DreamVoice exposes a comprehensive API allowing external plugins, minigames, and frameworks to interact with all voice subsystems.

---

## Dependency Setup

### Gradle (`build.gradle.kts`)
```kotlin
repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("fr.dreamin:dreamvoice-api:1.1.1")
}
```

### Maven (`pom.xml`)
```xml
<dependency>
    <groupId>fr.dreamin</groupId>
    <artifactId>dreamvoice-api</artifactId>
    <version>1.1.1</version>
    <scope>provided</scope>
</dependency>
```

---

## Service Locator Pattern

All DreamVoice services are registered in the Bukkit `ServicesManager` on plugin startup:

```java
import fr.dreamin.dreamvoice.api.wall.service.VoiceWallService;
import fr.dreamin.dreamvoice.api.speaker.service.VoiceSpeakerService;
import fr.dreamin.dreamvoice.api.recording.service.VoiceRecordingService;
import fr.dreamin.dreamvoice.api.projection.service.VoiceProjectionService;
import fr.dreamin.dreamvoice.api.wiretap.service.VoiceWiretapService;
import fr.dreamin.dreamvoice.api.radio.service.VoiceRadioService;
import fr.dreamin.dreamvoice.api.filter.service.VoiceFilterService;
import org.bukkit.Bukkit;

public class MyVoiceExtension {
    private final VoiceSpeakerService speakers;
    private final VoiceWallService voiceWall;
    private final VoiceRecordingService recordings;

    public MyVoiceExtension() {
        this.speakers = Bukkit.getServicesManager().load(VoiceSpeakerService.class);
        this.voiceWall = Bukkit.getServicesManager().load(VoiceWallService.class);
        this.recordings = Bukkit.getServicesManager().load(VoiceRecordingService.class);
    }
}
```

---

## Registered Services Registry

| Service Interface | Package | Responsibility |
| :--- | :--- | :--- |
| `VoiceWallService` | `fr.dreamin.dreamvoice.api.wall.service` | Wall occlusion physics, aperture diffraction, and particle debugging. |
| `VoiceSpeakerService` | `fr.dreamin.dreamvoice.api.speaker.service` | 3D positional speakers, dual-channel audio, and entity attachment. |
| `VoiceProjectionService` | `fr.dreamin.dreamvoice.api.projection.service` | Voice projection anchors, CCTV feeds, and bilateral listening. |
| `VoiceWiretapService` | `fr.dreamin.dreamvoice.api.wiretap.service` | Covert bugs, remote eavesdropping, and direct cassette recording. |
| `VoiceRadioService` | `fr.dreamin.dreamvoice.api.radio.service` | Walkie-talkie frequency channels and analog DSP filters. |
| `VoiceTransmitterService`| `fr.dreamin.dreamvoice.api.transmitter.service` | Point-to-point directional voice transmitters. |
| `VoiceRecordingService` | `fr.dreamin.dreamvoice.api.recording.service` | Raw Opus streaming, cassette item creation, and audio slicing. |
| `VoiceFilterService` | `fr.dreamin.dreamvoice.api.filter.service` | Real-time PCM DSP voice filter registry and active stacks. |
| `PlayerService` | `fr.dreamin.dreamvoice.api.player.service` | Voice player state management and metadata wrappers (`VPlayer`). |

---

## Listening to Voice Events

DreamVoice fires custom Bukkit events that plugins can intercept:

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import fr.dreamin.dreamvoice.api.player.event.PlayerJoinVoiceEvent;
import fr.dreamin.dreamvoice.api.player.event.PlayerLeaveVoiceEvent;

public class VoiceConnectionListener implements Listener {

    @EventHandler
    public void onVoiceJoin(PlayerJoinVoiceEvent event) {
        Player player = event.getPlayer();
        player.sendMessage("§aVoice connected! Wall acoustics are active.");
    }

    @EventHandler
    public void onVoiceLeave(PlayerLeaveVoiceEvent event) {
        Player player = event.getPlayer();
        // Clean up active radio or wiretaps if needed
    }
}
```
