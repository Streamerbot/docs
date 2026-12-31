---
title: MCP Get Action Info
description: Get information about an action on your Stream Deck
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
variables:
  - name: elgatoStreamDeckActionId
    type: string
    description: Unique identifier of the action
  - name: elgatoStreamDeckActionType
    type: string
    description: Type of the action
  - name: elgatoStreamDeckActionUuid
    type: string
    description: UUID of the plugin action
  - name: elgatoStreamDeckActionPluginId
    type: string
    description: Identifier of the plugin the action belongs to
  - name: elgatoStreamDeckActionTitle
    type: string
    description: Title of the action
    value: Mute Mic
  - name: elgatoStreamDeckActionState
    type: number
    description: Index of the current state, starting at `0`
    value: 0
  - name: elgatoStreamDeckActionStateCount
    type: number
    description: Number of states the action has
    value: 2
  - name: elgatoStreamDeckActionStateName
    type: string
    description: Name of the current state
  - name: elgatoStreamDeckActionController
    type: string
    description: The kind of control the action is on
  - name: elgatoStreamDeckActionRow
    type: number
    description: Row of the action, starting at `1`
    value: 1
  - name: elgatoStreamDeckActionColumn
    type: number
    description: Column of the action, starting at `1`
    value: 3
  - name: elgatoStreamDeckActionIsOnScreen
    type: bool
    description: Whether the action is on the page currently shown
    value: True
---

::note
Requires **Stream Deck 8.0** or later with its HTTP server enabled.
:read-more{to="/guide/integrations/elgato-stream-deck#stream-deck-mcp-server"}
::
