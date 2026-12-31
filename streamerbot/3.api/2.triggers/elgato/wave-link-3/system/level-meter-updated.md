---
title: Level Meter Updated
description: Triggers when the level meter has been updated in Wave Link 3
version: 1.1.0
parameters:
  - name: Type
    type: Select
    required: true
    description: |
      The kind of level meter to listen to
      Options: `Mix`, `Input`, `Output`, `Channel`
  - name: Target
    type: Select
    required: true
    description: The mix, input, output or channel to listen to
variables:
  - name: type
    type: string
    description: The kind of level meter
  - name: id
    type: string
    description: Identifier of the target
  - name: name
    type: string
    description: Name of the target
  - name: left
    type: number
    description: Level of the left channel
  - name: right
    type: number
    description: Level of the right channel
  - name: subId
    type: string
    description: Identifier of the input on the device, only available for inputs
---

::warning
Level meters update many times per second. Keep the actions that use this trigger small
::
