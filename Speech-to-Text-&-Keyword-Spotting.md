# Speech-to-Text & Realtime Keyword Spotting

The **Speech** module (`plugins/DreamVoice/modules/speech/`) brings speech-to-text transcription, offline Vosk language model support, realtime keyword spotting (KWS), and interactive transcription stations to Minecraft.

---

## 1. Realtime Keyword Spotting (KWS)

The Keyword Spotting engine listens asynchronously to incoming 20ms microphone packets with virtually zero impact on server ticks.

### Constrained Vosk Grammar
Unlike heavy full-dictionary speech recognizers, DreamVoice builds an optimized, **constrained grammar JSON array** containing only registered keywords and `[unk]` (unknown sound):

```json
["bonjour", "salut", "help", "ouvre toi", "open door", "[unk]"]
```

* **Zero Hallucinations**: Vosk can only resolve words in the whitelist or discard the audio as unknown noise (`[unk]`).
* **Ultra-Low CPU Usage**: Recognition graph traversals are minuscule compared to full language models.
* **Instant State Reset**: As soon as a keyword triggers, `recognizer.reset()` is invoked so consecutive frames of the same word don't re-trigger.
* **Noise Gate & Silence Timeout**:
  * `min_energy_threshold`: Blocks quiet background room noise and breathing from feeding the recognizer.
  * `silence_reset_ms`: Purges the phonetic buffer after a speech pause, eliminating phantom residue across phrases.

### Keywords Configuration (`modules/speech/keywords.json`)

```json
{
  "keywords": [
    {
      "id": "open",
      "words": ["open sesame", "ouvre toi", "open door"],
      "confidence": 0.75,
      "permission": ""
    },
    {
      "id": "help",
      "words": ["help", "help me", "au secours", "aide"],
      "confidence": 0.70,
      "permission": "dreamvoice.keyword.help"
    }
  ]
}
```

---

## 2. Interactive Audio Cassette Transcription Stations

Players can convert audio recordings on **Cassette Items** into readable **Written Books (`Material.WRITTEN_BOOK`)** in-game:

1. Right-click with an Audio Cassette on a configured station block (`LECTERN`, `JUKEBOX`, or custom material).
2. The station displays analysis visual effects (particles and sounds) and status feedback via `ACTION_BAR`, `CHAT`, or `TITLE`.
3. When analysis completes, a formatted Written Book is generated with timestamps, speaker names, and paginated transcripts:
   ```text
   [00:04] Alice: Did you find the key?
   [00:07] Bob: Yes, it was inside the locker.
   ```
4. If used on an empty Lectern, the book is automatically placed onto the lectern stand.

---

## 3. Hybrid Engine: Local Vosk vs Sidecar Whisper

DreamVoice supports two transcription architectures configured in `modules/speech/config.json`:

* **`LOCAL` Mode (Default)**: Runs entirely inside the Java Virtual Machine using offline Kaldi / Vosk models. No external dependencies or network traffic.
* **`SIDECAR` Mode**: Offloads transcription via asynchronous HTTP to an external Whisper container running `faster-whisper` on GPU/CPU. Includes automatic fallback to local Vosk (`fallback_to_local`).
  * Dedicated FastAPI server code provided in `sidecar-speech/`.
  * Official Pterodactyl Egg provided in `egg-dreamvoice-transcription.json`.

---

## 4. Model Catalog & Commands

### Installing Speech Models
Official models are downloaded asynchronously without freezing the server:

```text
/voice speech download <code|id>
```

#### Lightweight Small Models (Recommended for KWS & low RAM)
* `fr` : French Small (41MB)
* `en` : English US Small (40MB)
* `de` : German Small (45MB)
* `es` : Spanish Small (39MB)
* `it` : Italian Small (48MB)
* `ja` : Japanese Small (48MB)
* `ru` : Russian Small (45MB)
* `pt` : Portuguese Small (31MB)
* `nl` : Dutch Small (39MB)
* `zh` : Chinese Small (42MB)

#### High-Accuracy Big Server Models
* `fr-big` : French Big Server (1.4GB)
* `en-big` : English US Big Server (1.8GB)
* `de-big` : German Big Server (1.9GB)
* `es-big` : Spanish Big Server (1.4GB)
* `it-big` : Italian Big Server (1.2GB)
* `ja-big` : Japanese Big Server (1.0GB)
* `ru-big` : Russian Big Server (1.8GB)
* `zh-big` : Chinese Big Server (1.3GB)
* `hi-big` : Hindi Big Server (1.5GB)
* `uk-big` : Ukrainian Big Server (343MB)

### Inspection & Debugging
* `/voice speech models`: Lists installed models and highlights the active one.
* `/voice speech setmodel <modelName>`: Changes the active model.
* `/voice speech debug [player]`: Subscribes to real-time speech debug notifications in chat.
* `/voice speech keywords`: Displays all active keyword rules and aliases.
* `/voice speech reload`: Hot-reloads speech configuration, keywords, and grammar rules.

---

## 5. Bukkit Event: `VoiceKeywordSpokenEvent`

External plugins can listen to spoken keywords to trigger custom mechanics, secret doors, or spellcasting:

```java
import fr.dreamin.dreamvoice.api.speech.event.VoiceKeywordSpokenEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MagicSpellListener implements Listener {

    @EventHandler
    public void onKeywordSpoken(VoiceKeywordSpokenEvent event) {
        if ("open".equals(event.getKeyword().id())) {
            event.getPlayer().sendMessage("§aThe hidden door slides open!");
            // Open door logic...
        }
    }
}
```
