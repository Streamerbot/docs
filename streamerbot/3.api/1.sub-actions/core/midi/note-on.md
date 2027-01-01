---
title: Note On
description: Send a MIDI Note On message with Streamer.bot
csharpMethods:
  - MidiSendNoteOn
  - MidiSendNoteOnByName
---

::read-more{to="https://midi.org/summary-of-midi-1-0-messages"}
Read more about MIDI messages at **midi.org**
::

## Parameters
### `Name`
Enter a name for this MIDI event

### `Device`
Select a configured MIDI device to send the message to

### `Channel`
Select a MIDI channel

- *Optional* - Leave blank to broadcast to all channels

### `Note`
Enter a custom value for the `Note Type` (MIDI Byte 2), or use the `Learn From` option to auto-fill values from your device

### `Veolcity`
Enter a custom note `Velocity` (MIDI Byte 3), or use the `Learn From` option to auto-fill values from your device

### `Duration`
Enter a hold duration, in milliseconds

### `Send Note Off`
Toggle to send a `NoteOff` message at the end of the configured [duration](#duration)
