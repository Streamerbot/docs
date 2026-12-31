---
title: MCP Set Device Brightness
description: Change the brightness of a Stream Deck device
version: 1.1.0
parameters:
  - name: Device
    type: Select
    required: true
    description: Select the Stream Deck device
  - name: Brightness
    type: Text
    required: true
    description: Brightness from `0` to `100`. Supports `%variables%`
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
