---
name: TwitchUpdateCustomPowerUp
title: TwitchUpdateCustomPowerUp
description: Change the settings of a Twitch Custom Power-up, owned by Streamer.bot. Leave out any setting you do not want to change
version: 1.1.0
parameters:
  - name: customPowerUpId
    import: twitch/custom-power-ups/id
  - name: title
    description: New title
  - name: prompt
    description: New prompt
  - name: bits
    type: number
    description: New cost in Bits
  - name: backgroundColor
    description: New background color in hex, such as `#9147FF`
  - name: globalCooldown
    type: number
    description: Cooldown in seconds. `0` turns the cooldown off
  - name: maxPerStream
    type: number
    description: Maximum redemptions per stream. `0` turns the limit off
  - name: maxPerUserPerStream
    type: number
    description: Maximum redemptions per user per stream. `0` turns the limit off
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          string customPowerUpId = "4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5";

          // Only change the cost and the cooldown
          CPH.TwitchUpdateCustomPowerUp(customPowerUpId, bits: 250, globalCooldown: 60);
          return true;
      }
  }
---
