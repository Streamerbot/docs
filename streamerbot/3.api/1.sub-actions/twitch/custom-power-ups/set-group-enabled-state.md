---
title: Set Group Enabled State
description: Enable or disable every Twitch Custom Power-up in a group
version: 1.1.0
parameters:
  - name: Group
    type: Select
    required: true
    description: Select a Custom Power-up group
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      State
      Options: `Enabled`, `Disabled`, `Toggle`
csharpMethods:
  - TwitchCustomPowerUpGroupEnable
  - TwitchCustomPowerUpGroupDisable
  - TwitchCustomPowerUpGroupToggleEnable
---

::warning
Only Custom Power-ups created by Streamer.bot can be changed
::
