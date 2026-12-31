---
title: MCP Get Device Info
description: Get information about a connected Stream Deck device
version: 1.1.0
parameters:
  - name: Device
    type: Select
    required: true
    description: Select the Stream Deck device
variables:
  - name: elgatoStreamDeckDeviceId
    type: string
    description: Unique identifier of the device
  - name: elgatoStreamDeckDeviceName
    type: string
    description: Name of the device
    value: Stream Deck XL
  - name: elgatoStreamDeckDeviceType
    type: string
    description: Type of the device
  - name: elgatoStreamDeckDeviceProfileCount
    type: number
    description: Number of profiles on the device
    value: 4
  - name: elgatoStreamDeckDeviceBrightness
    type: number
    description: Brightness of the device, `-1` when unknown
    value: 70
  - name: elgatoStreamDeckDeviceSleepTimeoutMinutes
    type: number
    description: Minutes until the device goes to sleep, `-1` when unknown
    value: 30
  - name: elgatoStreamDeckDeviceKeyRows
    type: number
    description: Number of key rows
    value: 4
  - name: elgatoStreamDeckDeviceKeyColumns
    type: number
    description: Number of key columns
    value: 8
  - name: elgatoStreamDeckDeviceDialCount
    type: number
    description: Number of dials
    value: 0
---

::note
Requires **Stream Deck 8.0** or later with its HTTP server enabled.
:read-more{to="/guide/integrations/elgato-stream-deck#stream-deck-mcp-server"}
::
