---
name: GetPoints
title: GetPoints
description: Get the points of a user. Returns `0` if the user is not known
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the point definition
          Guid pointId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          CPH.TryGetArg("userName", out string userName);

          long points = CPH.GetPoints(userName, Platform.Twitch, pointId);
          CPH.SetArgument("points", points);
          return true;
      }
  }
---
