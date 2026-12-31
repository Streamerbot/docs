---
name: AddPoints
title: AddPoints
description: Add points to a user
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
  - name: amount
    type: number
    description: Number of points
  - name: useMultipliers
    import: core/points/use-multipliers
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the point definition
          Guid pointId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          CPH.TryGetArg("userName", out string userName);

          CPH.AddPoints(userName, Platform.Twitch, pointId, 100);
          return true;
      }
  }
---
