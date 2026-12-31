---
name: GetPointDefinitions
title: GetPointDefinitions
description: Get a list of all point definitions
version: 1.1.0
example: |
  using System;
  using System.Collections.Generic;

  public class CPHInline
  {
      public bool Execute()
      {
          foreach (PointDefinitionDto definition in CPH.GetPointDefinitions())
          {
              CPH.LogInfo($"{definition.Name}: {definition.Id}");
          }
          return true;
      }
  }
---
