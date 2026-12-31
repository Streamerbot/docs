---
name: TwitchGetCustomPowerUps
title: TwitchGetCustomPowerUps
description: Get a list of your Twitch Custom Power-ups
version: 1.1.0
example: |
  using System;
  using System.Collections.Generic;

  public class CPHInline
  {
      public bool Execute()
      {
          foreach (TwitchCustomPowerUp powerUp in CPH.TwitchGetCustomPowerUps())
          {
              CPH.LogInfo($"{powerUp.Title} costs {powerUp.BitsCost} Bits");
          }
          return true;
      }
  }
---
