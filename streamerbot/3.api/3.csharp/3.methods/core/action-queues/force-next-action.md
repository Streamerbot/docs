---
name: ForceNextAction
title: ForceNextAction
description: Run the next pending action in a paused action queue. Returns `true` if an action was run
version: 1.1.0
parameters:
  - name: queueId
    import: core/action-queues/queue-id
  - name: blocking
    type: boolean
    description: Set to `true` to wait for the action to complete
    default: false
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the queue
          Guid queueId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          // Run the next action and wait for it to complete
          bool didRun = CPH.ForceNextAction(queueId, true);
          return true;
      }
  }
---
