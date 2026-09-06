# Radios & Transmitters

The **Radio & Transmitter** modules enable long-range communications, walkie-talkie networks, and point-to-point emergency links.

---

## Key Features

* **Frequency Channels**: Multiple players can join a frequency (e.g. `102.5 MHz`) to speak with each other across infinite distance.
* **Integrated Walkie-Talkie Filter**: Automatically applies analog telephone/radio band-pass filters (`300Hz - 3400Hz`) with subtle saturation.
* **Audio Mic Clicks**: Simulates realistic push-to-talk mic clicks when opening and closing radio transmissions.
* **Distance Transmitters**: Point-to-point locational relays with custom broadcast ranges.

---

## Java API Usage

```java
VoiceRadioService radioService = DreamVoice.getService(VoiceRadioService.class);

// Create a radio frequency channel:
VoiceRadio radio = radioService.createRadio("security_channel", 145.5);

// Add players to frequency:
radio.addMember(officer1.getUniqueId());
radio.addMember(officer2.getUniqueId());

// Set custom radio filter:
radio.setFilterId("phone");
```
