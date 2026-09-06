# DSP Voice Filters

The **DSP Voice Filters** module provides real-time Digital Signal Processing (DSP) applied to 16-bit 48kHz mono PCM audio before packet encoding.

---

## Built-In Filter Catalog

| Filter ID | Effect Description | Acoustic Processing |
| :--- | :--- | :--- |
| `disguise` | Pitch shifts and modulates formants to obscure identity while remaining intelligible. | Granular pitch shift + subtle ring modulation. |
| `robot` | Synthesizes a vocoder robotic monotone. | Fast Fourier Transform (FFT) pitch quantization. |
| `phone` | Simulates an analog telephone or walkie-talkie speaker. | Band-pass filter (300 Hz - 3400 Hz) with soft clipping. |
| `pitch_high`| Raises pitch by 4 semitones (helium effect). | Time-domain pitch shifting. |
| `pitch_low` | Lowers pitch by 4 semitones (deep demonic voice). | Time-domain pitch shifting. |
| `whisper` | Low-pass filter removing breathiness and vocal transients. | 1.2 kHz low-pass filter with noise gate. |
| `reverse` | Reverses audio samples within small time windows for cryptic speech. | Circular buffer reversal. |

---

## In-Game Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/voice filter list` | `dreamvoice.voice.filter` | Lists all registered DSP voice filters. |
| `/voice filter add <filter_id> [player]` | `dreamvoice.voice.filter.apply` | Applies a voice filter to target player. |
| `/voice filter remove <filter_id> [player]` | `dreamvoice.voice.filter.apply` | Removes a filter from target player. |
| `/voice filter clear [player]` | `dreamvoice.voice.filter.apply` | Clears all active filters from target player. |

---

## Java API & Integration

### Service Retrieval
```java
import fr.dreamin.dreamvoice.api.filter.service.VoiceFilterService;
import fr.dreamin.dreamvoice.api.filter.model.VoiceFilter;
import org.bukkit.Bukkit;

VoiceFilterService filterService = Bukkit.getServicesManager().load(VoiceFilterService.class);
```

### Applying & Removing Filters
```java
// Apply disguise filter when wearing a stealth mask:
filterService.addFilter(player.getUniqueId(), "disguise");

// Remove filter when mask is unequipped:
filterService.removeFilter(player.getUniqueId(), "disguise");

// Clear all active filters:
filterService.clearFilters(player.getUniqueId());
```

### Creating Custom DSP Filters
Implement the `VoiceFilter` interface and register it:

```java
public class MegaphoneFilter implements VoiceFilter {
    @Override
    public String getId() {
        return "megaphone";
    }

    @Override
    public int getPriority() {
        return 100;
    }

    @Override
    public short[] process(UUID playerUuid, short[] samples) {
        short[] output = new short[samples.length];
        for (int i = 0; i < samples.length; i++) {
            // Apply slight distortion and gain boost:
            int boosted = (int) (samples[i] * 1.5f);
            output[i] = (short) Math.max(Short.MIN_VALUE, Math.min(Short.MAX_VALUE, boosted));
        }
        return output;
    }
}

// Register into DreamVoice:
filterService.registerFilter(new MegaphoneFilter());
```
