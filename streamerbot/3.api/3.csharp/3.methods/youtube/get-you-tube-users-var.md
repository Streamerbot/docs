---
name: GetYouTubeUsersVar
title: GetYouTubeUsersVar
description: Get a list of all YouTube users with a given variable, along with their values
version: 0.2.0
parameters:
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
example: |
  using System;
  using System.Collections.Generic;

  public class CPHInline
  {
      public bool Execute()
      {
          List<UserVariableValue<long>> users = CPH.GetYouTubeUsersVar<long>("myVar", true);

          foreach (UserVariableValue<long> user in users)
          {
              CPH.LogInfo($"{user.UserName}: {user.Value}");
          }
          return true;
      }
  }
---

:read-more{to="/api/csharp/classes/user-variable-value"}
