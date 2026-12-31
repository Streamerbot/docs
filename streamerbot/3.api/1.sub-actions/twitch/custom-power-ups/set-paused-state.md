---
title: Set Paused State
description: Pause or unpause a Twitch Custom Power-up
version: 1.1.0
parameters:
  - name: Custom Power-Up
    type: Select
    required: true
    description: Select the Custom Power-up
  - name: State
    type: Select
    required: true
    default: Paused
    description: |
      State
      Options: `Paused`, `Unpaused`, `Toggle`
csharpMethods:
  - TwitchPauseCustomPowerUp
  - TwitchUnpauseCustomPowerUp
---

::warning
Only Custom Power-ups created by Streamer.bot can be changed
::
