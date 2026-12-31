---
title: MCP Set Action Icon
description: Change the icon of an action on your Stream Deck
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
  - name: Action
    type: Select
    required: true
    description: Select an action (key or dial) on the page
  - name: Image
    type: Text
    required: true
    description: The image to use, as a file path, a base64 string or a data URI. Supports `%variables%`
  - name: State
    type: Text
    description: Index of the state to change, starting at `0`. Leave empty to change every state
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

::warning
This only works for an action on the page currently shown on the device. The change is saved to the Stream Deck profile
::
