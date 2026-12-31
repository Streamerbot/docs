---
name: YouTubeBanUserByName
title: YouTubeBanUserByName
description: Bans the selected YouTube user from the given broadcast, by name
version: 0.2.4
parameters:
  - name: userName
    import: core/users/username
  - name: broadcastId
    description: The ID of the broadcast. Leave empty to use the latest monitored broadcast
    default: null
---
