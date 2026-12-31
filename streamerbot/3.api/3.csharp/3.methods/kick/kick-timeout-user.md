---
name: KickTimeoutUser
title: KickTimeoutUser
description: Times out the selected Kick user for the selected duration
version: 1.0.0
parameters:
  - name: username
    import: core/users/username
  - name: duration
    description: How long the timeout lasts, in minutes
  - name: reason
    description: The reason, optional
    default: null
  - name: bot
    description: Set to `true` to use your bot account
    default: false
---