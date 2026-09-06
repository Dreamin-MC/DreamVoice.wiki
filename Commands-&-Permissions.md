# Complete Command Reference

This page provides the full list of in-game commands, arguments, and required permissions available in **DreamVoice**.

---

## `/dreamvoice` (alias: `/dv`)
Central administration, live module status, and persistence management.

| Command | Permission | Description |
|---|---|---|
| `/dv status` | `dreamvoice.admin` | Shows global status and active counts across all modules |
| `/dv save [all|speakers|wiretaps|projections|radios|transmitters]` | `dreamvoice.admin.save` | Saves persistent data modules to disk |
| `/dv load [all|speakers|wiretaps|projections|radios|transmitters]` | `dreamvoice.admin.load` | Reloads persistent data modules from disk |
| `/dv reload [all|config|data|<module>]` | `dreamvoice.admin.reload` | Reloads configuration, saved data, or both live |

---

## `/voicewall`
Manages wall voice occlusion, acoustic diffraction, and visual debugging.

| Command | Permission | Description |
|---|---|---|
| `/voicewall info` | `dreamvoice.wall.manage` | Displays VoiceWall status, active mode, max distance, and diffraction settings |
| `/voicewall toggle` | `dreamvoice.wall.manage` | Enables or disables the VoiceWall system globally |
| `/voicewall mode <strict|realistic|off>` | `dreamvoice.wall.manage` | Changes wall occlusion mode (`strict`, `realistic`, `off`) |
| `/voicewall airdamping <true|false>` | `dreamvoice.wall.manage` | Toggles high-frequency distance air absorption |
| `/voicewall debug [player]` | `dreamvoice.wall.manage` | Toggles particle raycast visualization and real-time Action Bar audio diagnostics |

---

## `/speaker`
Manages 3D locational speakers, entity attachment, audio files, and recordings.

| Command | Permission | Description |
|---|---|---|
| `/speaker add <name> [range]` | `dreamvoice.speaker.manage` | Creates a 3D speaker at current coordinates (alias: `create`) |
| `/speaker remove <name|all>` | `dreamvoice.speaker.manage` | Deletes a speaker or all active speakers (alias: `delete`) |
| `/speaker list` | `dreamvoice.speaker.use` | Lists all active speakers with range, mode, and position |
| `/speaker info <name|all>` | `dreamvoice.speaker.manage` | Displays speaker details (attached entity, mode, allowed speakers) |
| `/speaker mode <name|all> <global|restricted>` | `dreamvoice.speaker.manage` | Sets speaking access mode |
| `/speaker link <name|all> <player>` | `dreamvoice.speaker.manage` | Authorizes a player on restricted speakers |
| `/speaker unlink <name|all> <player>` | `dreamvoice.speaker.manage` | Revokes speaking authorization from a player |
| `/speaker play record <name|all> <recordId> [loop]` | `dreamvoice.speaker.manage` | Plays a voice recording through speaker(s) with optional loop |
| `/speaker play file <name|all> <fileName> [loop]` | `dreamvoice.speaker.manage` | Plays a local audio file from `sounds/` |
| `/speaker play url <name|all> <url> [loop]` | `dreamvoice.speaker.manage` | Streams an online audio URL |
| `/speaker stop <name|all>` | `dreamvoice.speaker.manage` | Stops playback immediately |

---

## `/projection`
Manages directional voice projections and body anchors.

| Command | Permission | Description |
|---|---|---|
| `/projection create <name> [range]` | `dreamvoice.projection.manage` | Creates a projection anchor at current coordinates |
| `/projection remove <name>` | `dreamvoice.projection.manage` | Removes a projection anchor |
| `/projection list` | `dreamvoice.projection.use` | Lists all active projections |
| `/projection info <name>` | `dreamvoice.projection.manage` | Displays projection parameters and listeners |
| `/projection filter <name> <filterId|none>` | `dreamvoice.projection.manage` | Applies a DSP voice filter (e.g. `disguise`, `robot`, `phone`) |
| `/projection emit-player <name> <true|false>` | `dreamvoice.projection.manage` | Toggles whether projected voice also plays from the player's physical body |
| `/projection hear-environment <name> <true|false>` | `dreamvoice.projection.manage` | Toggles whether owner hears audio around the remote anchor |

---

## `/wiretap`
Manages covert listening bugs and surveillance.

| Command | Permission | Description |
|---|---|---|
| `/wiretap place <name> [range]` | `dreamvoice.wiretap.manage` | Plants a listening bug at current position |
| `/wiretap remove <name>` | `dreamvoice.wiretap.manage` | Removes a wiretap |
| `/wiretap list` | `dreamvoice.wiretap.use` | Lists active wiretaps and eavesdropping listeners |
| `/wiretap info <name>` | `dreamvoice.wiretap.manage` | Displays wiretap status, range, filter, and recording state |
| `/wiretap listen <name>` | `dreamvoice.wiretap.listen` | Toggles eavesdropping on a wiretap |
| `/wiretap filter <name> <filterId|none>` | `dreamvoice.wiretap.manage` | Sets a DSP filter on wiretap audio |
| `/wiretap record start <name>` | `dreamvoice.wiretap.record` | Starts recording wiretap audio to memory |
| `/wiretap record stop <name> [giveCassette]` | `dreamvoice.wiretap.record` | Stops recording and optionally produces a physical Cassette item |

---

## `/radio` & `/transmitter`
Long-range communications and walkie-talkies.

| Command | Permission | Description |
|---|---|---|
| `/radio create <name> [frequency]` | `dreamvoice.radio.manage` | Creates a radio channel |
| `/radio remove <name>` | `dreamvoice.radio.manage` | Removes a radio channel |
| `/radio list` | `dreamvoice.radio.use` | Lists radio channels and frequencies |
| `/radio info <name>` | `dreamvoice.radio.manage` | Displays channel frequency, members, and filter |
| `/radio filter <name> <filterId|none>` | `dreamvoice.radio.manage` | Sets a DSP audio filter on the radio frequency |
| `/radio join <name>` | `dreamvoice.radio.use` | Joins a radio frequency |
| `/radio leave <name>` | `dreamvoice.radio.use` | Leaves a radio frequency |

---

## `/record`
Manages audio recordings and interactive cassette items.

| Command | Permission | Description |
|---|---|---|
| `/record start` | `dreamvoice.record.manage` | Starts recording your voice |
| `/record stop` | `dreamvoice.record.manage` | Stops recording and produces an interactive Cassette |
| `/record slice <recordId> <startSec> <durationSec>` | `dreamvoice.record.manage` | Extracts an exact audio segment into a new cassette |
| `/record slice-last <recordId> <durationSec>` | `dreamvoice.record.manage` | Extracts the last N seconds of a recording |
| `/record url <title> <url>` | `dreamvoice.record.manage` | Converts an audio URL into a playable cassette |
| `/record file <title> <fileName>` | `dreamvoice.record.manage` | Converts a local sound file into a cassette |
