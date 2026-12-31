---
name: SpendPoints
title: SpendPoints
description: Take points from a user, but only if they have enough. Returns `true` if the points were spent
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
  - name: cost
    type: number
    description: Number of points to spend
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the point definition
          Guid pointId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          CPH.TryGetArg("userName", out string userName);

          if (!CPH.SpendPoints(userName, Platform.Twitch, pointId, 500))
          {
              CPH.SendMessage($"{userName}, you do not have enough points!");
          }
          return true;
      }
  }
---
