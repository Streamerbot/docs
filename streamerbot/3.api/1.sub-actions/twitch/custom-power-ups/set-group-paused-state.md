---
title: Set Group Paused State
description: Pause or unpause every Twitch Custom Power-up in a group
version: 1.1.0
parameters:
  - name: Group
    type: Select
    required: true
    description: Select a Custom Power-up group
  - name: State
    type: Select
    required: true
    default: Paused
    description: |
      State
      Options: `Paused`, `Unpaused`, `Toggle`
csharpMethods:
  - TwitchCustomPowerUpGroupPause
  - TwitchCustomPowerUpGroupUnpause
  - TwitchCustomPowerUpGroupTogglePause
---

::warning
Only Custom Power-ups created by Streamer.bot can be changed
::
