---
name: SetYouTubeUsersVarById
title: SetYouTubeUsersVarById
description: Set a user variable to the same value for several YouTube users, by user ID
version: 0.2.0
parameters:
  - name: userIds
    description: The IDs of the users
  - name: varName
    import: core/globals/name
  - name: value
    description: The new value
  - name: persisted
    import: core/globals/persisted
example: |
  using System;
  using System.Collections.Generic;

  public class CPHInline
  {
      public bool Execute()
      {
          var userIds = new List<string> { "123456789", "987654321" };

          CPH.SetYouTubeUsersVarById(userIds, "myVar", 100, true);
          return true;
      }
  }
---
