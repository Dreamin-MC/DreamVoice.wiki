# Wiretaps & Surveillance Bugs

The **Wiretap** module provides covert audio surveillance. Players or admins can plant hidden listening bugs in the environment or attach them directly to players/entities to eavesdrop on private conversations.

---

## Key Features

* **Covert Audio Relays**: Wiretaps capture voice packets within their radius and forward them to authorized listeners anywhere on the server.
* **Entity Pinning**: Attach wiretaps to moving entities (NPCs, animals, vehicles, players' coats).
* **Direct Cassette Recording**: Record wiretap sessions directly to memory and extract them as physical interactive Cassettes via `/wiretap record stop <name> true`.
* **Audio Filters**: Apply phone, radio, or distortion filters to wiretap feeds.

---

## Java API Usage

```java
VoiceWiretapService wiretapService = DreamVoice.getService(VoiceWiretapService.class);

// Plant a wiretap at coordinates:
VoiceWiretap bug = wiretapService.createWiretap("office_desk", location, 10.0);

// Attach wiretap to an entity:
bug.setAttachedEntity(targetPlayer);

// Add an authorized listener:
bug.addListener(investigator.getUniqueId());

// Start recording:
wiretapService.startRecording("office_desk");

// Stop recording and save .dv file:
VoiceRecording rec = wiretapService.stopRecording("office_desk");
```
