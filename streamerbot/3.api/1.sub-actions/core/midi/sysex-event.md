---
title: Sysex Event
description: Send a MIDI System Exclusive (SysEx) message with Streamer.bot
version: 1.1.0
parameters:
  - name: Name
    type: Text
    description: Enter a name for this MIDI event
  - name: Device
    type: Select
    required: true
    description: Select a configured MIDI device to send the message to
  - name: Advanced Raw Input
    type: Toggle
    default: false
    description: Enter the full message yourself instead of building it from the fields below
  - name: Raw Hex Payload
    type: Text
    description: |
      The full message as space separated hex bytes, including the starting `F0` and the ending `F7`

      Only used when `Advanced Raw Input` is enabled
  - name: Manufacturer
    type: Text
    description: Manufacturer ID, in hex
  - name: Device ID
    type: Text
    description: Device ID, in hex. Use `7F` to address every device
  - name: Model ID
    type: Text
    description: Model ID, in hex
  - name: Command
    type: Text
    description: Command byte, in hex
  - name: Payload Bytes
    type: Text
    description: The data to send, as space separated hex bytes
  - name: Checksum
    type: Select
    default: None
    description: Checksum to add to the end of the message
    options:
      - value: None
        description: Do not add a checksum
      - value: Roland 7-Bit
        description: Add a Roland style checksum
      - value: Yamaha 7-Bit
        description: Add a Yamaha style checksum
---

::tip
You can capture a message from your own device to fill in the fields
::

::read-more{to="https://midi.org/summary-of-midi-1-0-messages"}
Read more about MIDI messages at **midi.org**
::
