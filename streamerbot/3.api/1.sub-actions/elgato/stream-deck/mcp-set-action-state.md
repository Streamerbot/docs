---
title: MCP Set Action State
description: Change the current state of an action on your Stream Deck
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
  - name: State
    type: Text
    required: true
    description: Index of the state to switch to, starting at `0`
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
This only works for an action on the page currently shown on the device
::
