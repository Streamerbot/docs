---
name: ForceActionById
title: ForceActionById
description: Run a specific pending action from a paused action queue. Returns `true` if the action was run
version: 1.1.0
parameters:
  - name: queueId
    import: core/action-queues/queue-id
  - name: runnableActionId
    description: The `RunnableActionId` of the waiting action, from `GetPausedActions`
  - name: blocking
    type: boolean
    description: Set to `true` to wait for the action to complete
    default: false
---
