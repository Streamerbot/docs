---
name: AwardPointsToAll
title: AwardPointsToAll
description: Give points to all users. Returns the number of users who got points
version: 1.1.0
parameters:
  - name: pointId
    import: core/points/point-id
  - name: amount
    type: number
    description: Number of points
  - name: onlyActive
    type: boolean
    description: Set to `true` to only give points to users who are currently present
  - name: platform
    description: Only give points to users of this platform. Leave out for every platform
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

          // Give 50 points to everyone who is present on Twitch
          int count = CPH.AwardPointsToAll(pointId, 50, true, Platform.Twitch);
          return true;
      }
  }
---
