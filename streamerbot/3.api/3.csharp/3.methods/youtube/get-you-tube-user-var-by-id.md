---
name: GetYouTubeUserVarById
title: GetYouTubeUserVarById
description: Get the value of a user variable of a YouTube user, by user ID
version: 0.2.0
parameters:
  - name: userId
    import: core/users/id
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          CPH.TryGetArg("userId", out string userId);

          long value = CPH.GetYouTubeUserVarById<long>(userId, "myVar", true);
          CPH.LogInfo($"The value is {value}");
          return true;
      }
  }
---
