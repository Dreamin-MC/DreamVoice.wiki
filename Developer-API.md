# Developer API Guide

DreamVoice exposes a comprehensive API allowing external plugins, minigames, and frameworks to interact with all voice subsystems.

---

## Dependency Setup

DreamVoice API is published to both **JitPack** and **GitHub Packages**. You can choose whichever repository fits your project's build pipeline.

### Option A: JitPack (Recommended for Open-Source)

JitPack allows building and consuming any public release tag directly from GitHub without needing personal access tokens.

#### Gradle Kotlin DSL (`build.gradle.kts`)
```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("com.github.Dreamin-MC.DreamVoice:api:2.0.0")
}
```

#### Gradle Groovy (`build.gradle`)
```groovy
repositories {
    mavenCentral()
    maven { url = "https://jitpack.io" }
    maven { url = "https://repo.papermc.io/repository/maven-public/" }
}

dependencies {
    compileOnly "com.github.Dreamin-MC.DreamVoice:api:2.0.0"
}
```

#### Maven (`pom.xml`)
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
    <repository>
        <id>papermc</id>
        <url>https://repo.papermc.io/repository/maven-public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Dreamin-MC.DreamVoice</groupId>
        <artifactId>api</artifactId>
        <version>2.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

---

### Option B: GitHub Packages

If your infrastructure relies on GitHub Packages, authenticate using your GitHub username and a Personal Access Token (`GITHUB_TOKEN` with `read:packages` scope).

#### Gradle Kotlin DSL (`build.gradle.kts`)
```kotlin
repositories {
    mavenCentral()
    maven("https://maven.pkg.github.com/Dreamin-MC/DreamVoice") {
        credentials {
            username = System.getenv("GITHUB_ACTOR") ?: project.findProperty("gpr.user") as String? ?: ""
            password = System.getenv("GITHUB_TOKEN") ?: project.findProperty("gpr.token") as String? ?: ""
        }
    }
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("fr.dreamin:dreamvoice-api:2.0.0")
}
```

#### Maven (`pom.xml`)
Add server credentials in your `~/.m2/settings.xml`:
```xml
<servers>
    <server>
        <id>github-dreamvoice</id>
        <username>${env.GITHUB_ACTOR}</username>
        <password>${env.GITHUB_TOKEN}</password>
    </server>
</servers>
```

Then configure the repository in `pom.xml`:
```xml
<repositories>
    <repository>
        <id>github-dreamvoice</id>
        <url>https://maven.pkg.github.com/Dreamin-MC/DreamVoice</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>fr.dreamin</groupId>
        <artifactId>dreamvoice-api</artifactId>
        <version>2.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

---

## Service Locator Pattern

All DreamVoice services are registered in the Bukkit `ServicesManager` on plugin startup:

```java
import fr.dreamin.dreamvoice.api.wall.service.VoiceWallService;
import fr.dreamin.dreamvoice.api.room.service.VoiceRoomService;
import fr.dreamin.dreamvoice.api.speaker.service.VoiceSpeakerService;
import fr.dreamin.dreamvoice.api.recording.service.VoiceRecordingService;
import fr.dreamin.dreamvoice.api.speech.service.VoiceSpeechService;
import fr.dreamin.dreamvoice.api.projection.service.VoiceProjectionService;
import fr.dreamin.dreamvoice.api.wiretap.service.VoiceWiretapService;
import fr.dreamin.dreamvoice.api.radio.service.VoiceRadioService;
import fr.dreamin.dreamvoice.api.filter.service.VoiceFilterService;
import org.bukkit.Bukkit;

public class MyVoiceExtension {
    private final VoiceSpeakerService speakers;
    private final VoiceWallService voiceWall;
    private final VoiceRoomService roomService;
    private final VoiceSpeechService speechService;

    public MyVoiceExtension() {
        this.speakers = Bukkit.getServicesManager().load(VoiceSpeakerService.class);
        this.voiceWall = Bukkit.getServicesManager().load(VoiceWallService.class);
        this.roomService = Bukkit.getServicesManager().load(VoiceRoomService.class);
        this.speechService = Bukkit.getServicesManager().load(VoiceSpeechService.class);
    }
}
```

If your project utilizes the **DreamAPI** framework, you can alternatively retrieve services via:
```java
VoiceSpeechService speechService = DreamAPI.getAPI().getService(VoiceSpeechService.class);
```

---

## Registered Services Registry

| Service Interface | Package | Responsibility |
| :--- | :--- | :--- |
| `VoiceWallService` | `fr.dreamin.dreamvoice.api.wall.service` | Wall occlusion physics, aperture diffraction, and particle debugging. |
| `VoiceRoomService` | `fr.dreamin.dreamvoice.api.room.service` | Soundproof rooms, Cuboid spatial zones, reverb, and room filters. |
| `VoiceSpeakerService` | `fr.dreamin.dreamvoice.api.speaker.service` | 3D positional speakers, dual-channel audio, and entity attachment. |
| `VoiceProjectionService` | `fr.dreamin.dreamvoice.api.projection.service` | Voice projection anchors, CCTV feeds, and bilateral listening. |
| `VoiceWiretapService` | `fr.dreamin.dreamvoice.api.wiretap.service` | Covert bugs, remote eavesdropping, and direct cassette recording. |
| `VoiceRadioService` | `fr.dreamin.dreamvoice.api.radio.service` | Walkie-talkie frequency channels and analog DSP filters. |
| `VoiceTransmitterService`| `fr.dreamin.dreamvoice.api.transmitter.service` | Point-to-point directional voice transmitters. |
| `VoiceRecordingService` | `fr.dreamin.dreamvoice.api.recording.service` | Raw Opus streaming, cassette item creation, MP3/OGG export, and slicing. |
| `VoiceFilterService` | `fr.dreamin.dreamvoice.api.filter.service` | File-first DSP voice filter registry, compilation, and stack management. |
| `VoiceSpeechService` | `fr.dreamin.dreamvoice.api.speech.service` | Realtime keyword spotting, Vosk model management, and transcription stations. |
| `PlayerService` | `fr.dreamin.dreamvoice.api.player.service` | Voice player state management and metadata wrappers (`VPlayer`). |

---

## DreamAPI ItemRegistry Integration (`VoiceItemHandler`)

DreamVoice provides native voice handlers designed for DreamAPI custom items:

```java
import fr.dreamin.dreamvoice.api.item.VoiceItemHandler;
import fr.dreamin.dreamapi.api.item.model.ItemAction;
import java.time.Duration;

// Gas Mask: apply gasmask filter while worn
ItemDefinition.builder("gas_mask")
    .handler(ItemAction.SET_ARMOR, VoiceItemHandler.addFilter("gasmask"))
    .handler(ItemAction.REMOVE_ARMOR, VoiceItemHandler.removeFilter("gasmask"))
    .build();

// Stealth Device: temporary disguise filter for 30 seconds
ItemDefinition.builder("stealth_cloak")
    .handler(ItemAction.RIGHT_CLICK, VoiceItemHandler.timedFilter("disguise", Duration.ofSeconds(30)))
    .build();

// Police Walkie-Talkie: tune into frequency 142.5 on right-click
ItemDefinition.builder("walkie_talkie")
    .handler(ItemAction.RIGHT_CLICK, VoiceItemHandler.connectRadio("142.5"))
    .build();
```

---

## Event Interception

DreamVoice provides custom Bukkit events allowing plugins to intercept, cancel, or modify actions (such as restricting speakers, requiring walkie-talkie items, modifying cassette NBT, reacting to spoken keywords, or bypassing wall occlusion).

For the full event reference, class list, and implementation tutorials, see the **[Events & Hooks Reference](Events-&-Hooks)** page.
