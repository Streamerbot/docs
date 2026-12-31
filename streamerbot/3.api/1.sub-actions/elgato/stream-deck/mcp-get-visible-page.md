---
title: MCP Get Visible Page
description: Get the profile and page currently shown on a Stream Deck device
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
  - name: elgatoStreamDeckProfileId
    type: string
    description: Unique identifier of the profile
  - name: elgatoStreamDeckProfileName
    type: string
    description: Name of the profile
    value: Streaming
  - name: elgatoStreamDeckPageId
    type: string
    description: Unique identifier of the page
  - name: elgatoStreamDeckPageName
    type: string
    description: Name of the page
  - name: elgatoStreamDeckPageNumber
    type: number
    description: Number of the page, starting at `1`. `0` for folders and pinned pages
    value: 1
  - name: elgatoStreamDeckPageIsFolder
    type: bool
    description: Whether the page is a folder
    value: False
  - name: elgatoStreamDeckPageActionCount
    type: number
    description: Number of actions on the page
    value: 12
---

::note
Requires **Stream Deck 8.0** or later with its HTTP server enabled.
:read-more{to="/guide/integrations/elgato-stream-deck#stream-deck-mcp-server"}
::
