---
name: KickBanUser
title: KickBanUser
description: Bans the selected Kick user for the selected reason
version: 1.0.0
parameters:
  - name: userName
    import: core/users/username
  - name: reason
    description: The reason, optional
    default: null
  - name: bot
    description: Set to `true` to use your bot account
    default: false
---