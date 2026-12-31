---
title: Force Random Action
description: Run a random pending action from a paused Action Queue
version: 1.1.0
parameters:
  - name: Queue
    type: Select
    required: true
    description: Select an existing action queue. The queue should be paused
  - name: Execute in Context
    type: Toggle
    default: false
    description: Run the forced action as part of the current action, and wait for it to complete before continuing with the next sub-action
variables:
  - name: result
    type: bool
    description: Whether an action was run
    value: True
csharpMethods:
  - ForceRandomAction
---

The queue stays paused, only one randomly picked pending action is run and removed from the queue.

:read-more{to="/api/sub-actions/core/action-queues/set-action-queue-pause-state"}
