---
name: ForceRandomAction
title: ForceRandomAction
description: Run a random pending action from a paused action queue. Returns `true` if an action was run
version: 1.1.0
parameters:
  - name: queueId
    import: core/action-queues/queue-id
  - name: blocking
    type: boolean
    description: Set to `true` to wait for the action to complete
    default: false
---
