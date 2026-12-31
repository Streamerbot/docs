---
name: GetLeaderboard
title: GetLeaderboard
description: Get the users with the most points
version: 1.1.0
parameters:
  - name: pointId
    import: core/points/point-id
  - name: count
    type: number
    description: Number of users to get
    default: 10
  - name: offset
    type: number
    description: Number of users to skip
    default: 0
example: |
  using System;
  using System.Collections.Generic;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the point definition
          Guid pointId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          foreach (UserPointDto entry in CPH.GetLeaderboard(pointId, 5))
          {
              CPH.LogInfo($"{entry.UserId} ({entry.Platform}): {entry.Value}");
          }
          return true;
      }
  }
---
