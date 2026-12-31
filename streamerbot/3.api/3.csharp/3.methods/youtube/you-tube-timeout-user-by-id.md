---
name: YouTubeTimeoutUserById
title: YouTubeTimeoutUserById
description: Times out the selected YouTube user for the selected duration, by ID
version: 0.2.4
parameters:
  - name: userId
    import: core/users/id
  - name: duration
    description: How long the timeout lasts, in seconds
  - name: broadcastId
    description: The ID of the broadcast. Leave empty to use the latest monitored broadcast
    default: null
---
