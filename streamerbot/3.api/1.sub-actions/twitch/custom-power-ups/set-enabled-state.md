---
title: Set Enabled State
description: Enable or disable a Twitch Custom Power-up
version: 1.1.0
parameters:
  - name: Custom Power-Up
    type: Select
    required: true
    description: Select the Custom Power-up
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      State
      Options: `Enabled`, `Disabled`, `Toggle`
csharpMethods:
  - TwitchEnableCustomPowerUp
  - TwitchDisableCustomPowerUp
---

::warning
Only Custom Power-ups created by Streamer.bot can be changed
::
