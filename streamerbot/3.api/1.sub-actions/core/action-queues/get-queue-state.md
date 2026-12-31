---
title: Get Queue State
description: Check whether an Action Queue is paused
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
  - name: paused
    type: bool
    description: Whether the queue is paused
    value: False
csharpMethods:
  - IsQueuePaused
---
