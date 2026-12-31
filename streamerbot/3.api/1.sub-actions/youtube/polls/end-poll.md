---
title: End Poll
description: End the active poll on a YouTube broadcast
parameters:
  - name: Broadcast
    type: Select
    required: true
    description: |
      Select the broadcast to use. `From Variable` uses the `broadcast.id` variable
      Options: `All`, `Latest`, `From Variable`
variables:
  - name: success
    type: boolean
    description: Was the poll ended?
    value: True
---
