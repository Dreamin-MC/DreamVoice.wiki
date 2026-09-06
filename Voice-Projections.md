# Voice Projections (Body Anchors)

The **Voice Projection** module allows a player to project their voice to a remote location or anchor entity (virtual clones, CCTV intercoms, surveillance drones) while remaining in place.

---

## Key Features

* **Directional Projection**: Your voice originates from the anchor position instead of your physical body.
* **Unilateral or Bilateral**:
  * `emit-player true|false`: Choose whether your voice also plays locally from your player character.
  * `hear-environment true|false`: Choose whether you can hear players talking around the remote anchor location.
* **Voice Anonymization**: Combine with DSP filters (e.g. `disguise`, `robot`, `phone`) to disguise your identity.
* **Entity Attachment**: Projections can dynamically track moving entities.

---

## Java API Usage

```java
VoiceProjectionService projService = DreamVoice.getService(VoiceProjectionService.class);

// Create a projection anchor at target location:
VoiceProjection proj = projService.createProjection(player.getUniqueId(), "drone_feed", anchorLocation, 16.0);

// Configure projection settings:
proj.setEmitVoiceAtPlayer(false);    // Mutes physical body; sound only comes from anchor
proj.setHearPlayerEnvironment(true); // Hear sounds around the anchor
proj.setFilterId("disguise");        // Anonymizes the voice

projService.save();
```
