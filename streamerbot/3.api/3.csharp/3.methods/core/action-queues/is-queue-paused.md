---
name: IsQueuePaused
title: IsQueuePaused
description: Check whether an action queue is paused
version: 1.1.0
parameters:
  - name: queueId
    import: core/action-queues/queue-id
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          // ID of the queue
          Guid queueId = new Guid("4fcc2d13-9bcf-4c18-9d91-821a15f4b6e5");

          if (CPH.IsQueuePaused(queueId))
          {
              CPH.LogInfo("The queue is paused");
          }
          return true;
      }
  }
---
