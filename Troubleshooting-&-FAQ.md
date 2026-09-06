# Troubleshooting & FAQ

This page addresses common operational questions, network setup issues, and diagnostic resolutions.

---

## Frequently Asked Questions

### Sound is 100% blocked when standing next to a closed door
* **Cause**: In `STRICT_BLOCK` mode, if door materials are not defined in `materialOverrides`, the door block may be treated as solid obstacle.
* **Fix**: Ensure your `config.json` includes appropriate door overrides:
  ```json
  "materialOverrides": {
    "OAK_DOOR": 6.0,
    "IRON_DOOR": 15.0
  }
  ```
  Also verify that `diffraction.enabled` is set to `true`.

### Audio crackles or sounds distorted when speaking into a speaker
* **Cause**: In older versions, Opus packets were decoded multiple times across multiple iterations, corrupting the Opus decoder state.
* **Fix**: Upgrade to DreamVoice 1.1.1+ where `rawOpus` is decoded strictly once per packet. Additionally, ensure the speaker does not have an active conflicting DSP filter.

### `Netty EncoderException: String too big (was 17, max 16)`
* **Cause**: Simple Voice Chat imposes a strict 16-character limit on volume category identifiers sent over the network protocol.
* **Fix**: Keep custom volume category names under 16 characters (e.g. `dreamvoice_spk`).

### Cassette playback is choppy or lags the server
* **Cause**: Traditional audio players transcode audio through pure-Java Opus encoders.
* **Fix**: DreamVoice 1.1.1 uses `OpusAudioPlayer`, which streams pre-encoded Opus frames directly without CPU transcoding overhead.

---

## Diagnostic Checklist

1. **Verify Simple Voice Chat is connected**:
   Run `/voicechat test <player>` to ensure the UDP voice port is open and reachable.
2. **Inspect VoiceWall raycast paths in game**:
   Run `/voicewall debug` to visually see raycasts. Red lines indicate blocked paths; yellow lines indicate diffracted paths.
3. **Check console for startup errors**:
   Verify that `[DreamVoice] Simple Voice Chat compatibility layer initialized` appears during startup.
