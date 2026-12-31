---
title: MCP Switch Profile
description: Switch a Stream Deck device to a profile and page
version: 1.1.0
parameters:
  - name: Device
    type: Select
    required: true
    description: Select the Stream Deck device
  - name: Profile
    type: Select
    required: true
    description: Select a profile on the device
  - name: Page
    type: Select
    required: true
    description: Select a page of the profile
variables:
  - name: success
    type: bool
    description: Whether Stream Deck accepted the change
    value: True
---

::note
Requires **Stream Deck 8.0** or later with its HTTP server enabled.
:read-more{to="/guide/integrations/elgato-stream-deck#stream-deck-mcp-server"}
::
