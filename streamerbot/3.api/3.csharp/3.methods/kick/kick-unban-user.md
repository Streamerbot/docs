---
name: KickUnbanUser
title: KickUnbanUser
description: Unbans the selected Kick user
version: 1.0.0
parameters:
  - name: userName
    import: core/users/username
  - name: bot
    description: Set to `true` to use your bot account
    default: false
---