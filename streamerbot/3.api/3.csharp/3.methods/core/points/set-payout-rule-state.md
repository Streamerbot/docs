---
name: SetPayoutRuleState
title: SetPayoutRuleState
description: Enable or disable an automatic payout rule. Returns `false` if the rule does not exist or already has that state
version: 1.1.0
parameters:
  - name: configId
    description: The ID of the payout rule. Right-click a rule under `Services > Points` and select `Copy Rule ID`
  - name: enabled
    type: boolean
    description: The new state of the rule
---
