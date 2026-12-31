---
title: Get Queue Pending Count
description: Get the number of pending actions in an Action Queue
version: 1.1.0
parameters:
  - name: Queue
    type: Select
    required: true
    description: Select an existing action queue
variables:
  - name: queueId
    type: string
    description: Unique identifier of the queue
    value: 0f4d8b6e-9c0b-4a55-8a0b-7d5f0c2c1c11
  - name: pendingActions
    type: number
    description: Number of actions waiting in the queue
    value: 3
csharpMethods:
  - GetQueuePendingCount
---
