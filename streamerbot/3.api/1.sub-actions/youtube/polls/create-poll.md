---
title: Create Poll
description: Start a poll on a YouTube broadcast
parameters:
  - name: Broadcast
    type: Select
    required: true
    description: |
      Select the broadcast to use. `From Variable` uses the `broadcast.id` variable
      Options: `All`, `Latest`, `From Variable`
  - name: Question
    type: Text
    required: true
    description: Enter the question, up to 100 characters
  - name: Options
    type: List
    required: true
    description: Add 2 to 4 options, up to 35 characters each
variables:
  - name: success
    type: boolean
    description: Was the poll created?
    value: True
---
