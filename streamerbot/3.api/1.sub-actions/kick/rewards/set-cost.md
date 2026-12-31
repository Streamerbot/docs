---
title: Set Cost
description: Change the cost of a Kick channel reward
parameters:
  - name: Reward
    type: Select
    required: true
    description: Select the channel reward
  - name: Cost
    type: Text
    required: true
    description: Enter the new cost, or the value to use with the `Operator`. The lowest cost is `1`
  - name: Operator
    type: Select
    required: false
    default: None
    description: |
      The new cost is `{OLD COST} {OPERATOR} {COST}`. `None` sets the cost to the value you entered
      Options: `None`, `Add`, `Subtract`, `Multiply`, `Divide`
---

::tip
The reward must have been created through Streamer.bot (owned by your bot) in order to edit it.
::
