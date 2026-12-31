---
title: Update Custom Power-Up
description: Change the settings of a Twitch Custom Power-up
version: 1.1.0
parameters:
  - name: Custom Power-Up
    type: Select
    required: true
    description: Select the Custom Power-up
  - name: Title
    type: Text
    description: New title, from `1` to `45` characters
  - name: Prompt
    type: Text
    description: New prompt, up to `200` characters
  - name: Bits
    type: Text
    description: New cost in Bits, from `10` to `10000`
  - name: Bits Operator
    type: Select
    default: Set
    description: |
      How to apply the `Bits` value to the current cost
      Options: `Set`, `Add`, `Subtract`, `Multiply`, `Divide`
  - name: Background Color
    type: Text
    description: New background color in hex, such as `#9147FF`
  - name: Global Cooldown
    type: Text
    description: Cooldown in seconds, up to `604800` (7 days). `0` turns the cooldown off
  - name: Max per Stream
    type: Text
    description: Maximum redemptions per stream. `0` turns the limit off
  - name: Max per User per Stream
    type: Text
    description: Maximum redemptions per user per stream. `0` turns the limit off
csharpMethods:
  - TwitchUpdateCustomPowerUp
---

Every field supports `%variables%`. Leave a field empty to keep its current value.

::warning
Only Custom Power-ups created by Streamer.bot can be changed
::
