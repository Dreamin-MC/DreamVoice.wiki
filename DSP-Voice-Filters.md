# DSP Voice Filters

The **Voice Filter** module provides real-time Digital Signal Processing (DSP) over 16-bit 48kHz PCM audio samples, modifying player voices on the fly.

---

## Built-In Filters

| Filter ID | Name | Audio Characteristic |
|---|---|---|
| `disguise` | **Voice Anonymizer** | Spectral scrambling, amplitude modulation, and non-linear saturation that makes the voice unrecognizable while retaining intelligibility. |
| `robot` | **Robot Vocoder** | 50Hz metallic ring-modulation. |
| `phone` | **Radio / Telephone** | Band-pass frequency cut (300Hz - 3400Hz) with analog warmth. |
| `pitch_high` | **High Pitch** | Upward frequency resampler (+6 semitones). |
| `pitch_low` | **Low Pitch** | Downward frequency resampler (-6 semitones). |
| `whisper` | **Whisper** | High-pass breathing emphasis with suppressed fundamental frequencies. |
| `reverse` | **Spectral Inversion** | Reverses time blocks of PCM data. |

---

## Custom Filter Implementation

You can implement custom audio filters by implementing the `VoiceFilter` interface:

```java
public final class MegaphoneFilter implements VoiceFilter {

  @Override
  public @NotNull String getId() {
    return "megaphone";
  }

  @Override
  public short[] process(final short[] pcm) {
    short[] output = new short[pcm.length];
    for (int i = 0; i < pcm.length; i++) {
      double sample = pcm[i] / 32768.0;
      // Soft saturation distortion
      sample = Math.tanh(sample * 1.8);
      output[i] = (short) (sample * 32767.0);
    }
    return output;
  }
}
```

Register the custom filter:

```java
VoiceFilterService filterService = DreamVoice.getService(VoiceFilterService.class);
filterService.registerFilter(new MegaphoneFilter());
```
