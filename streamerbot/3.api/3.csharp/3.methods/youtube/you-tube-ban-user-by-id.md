---
name: YouTubeBanUserById
title: YouTubeBanUserById
description: Bans the selected YouTube user from the given broadcast, by ID
version: 0.2.4
parameters:
  - name: userId
    import: core/users/id
  - name: broadcastId
    description: The ID of the broadcast. Leave empty to use the latest monitored broadcast
    default: null
---
