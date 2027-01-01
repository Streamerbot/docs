---
title: Generic Event
description: Send a Generic MIDI message to your MIDI device
csharpMethods:
  - MidiSendRaw
  - MidiSendRawByName
---

::read-more{to="https://midi.org/summary-of-midi-1-0-messages"}
Read more about MIDI messages at **midi.org**
::

## Parameters
### `Name`
Enter a name for this MIDI event

### `Device`
Select a configured MIDI device to send the message to

### `Command`
Select the MIDI event type:

- `NoteOn`
- `NoteOff`
- `ControlChange`
- `PatchChange`
- `ChannelAfterTouch`
- `PitchWheelChange`

### `Channel`
Select a MIDI channel

- *Optional* - Leave blank to broadcast to all channels

### `Data1`
Enter a custom value for `Data1` (MIDI Byte 2), or use the `Learn From` option to auto-fill values from your device

### `Data2`
Enter a custom value for `Data2` (MIDI Byte 3), or use the `Learn From` option to auto-fill values from your device

### `Ignore NoteOff`
Ignore `NoteOff` events, useful for devices which send both `NoteOn` and `NoteOff` simultaneously
