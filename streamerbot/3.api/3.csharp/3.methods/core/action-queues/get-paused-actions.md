---
name: GetPausedActions
title: GetPausedActions
description: Get the actions that are waiting in a paused action queue
version: 1.1.0
parameters:
  - name: queueId
    import: core/action-queues/queue-id
example: |
  using System;
  using System.Collections.Generic;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the queue
          Guid queueId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          foreach (WaitingAction waiting in CPH.GetPausedActions(queueId))
          {
              CPH.LogInfo($"Action {waiting.ActionId} is waiting as {waiting.RunnableActionId}");
          }
          return true;
      }
  }
---
