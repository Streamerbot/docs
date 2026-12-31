---
name: UnsetKickUserVar
title: UnsetKickUserVar
description: Permanently deletes the value of a specific Kick user variable by the user's name
version: 1.0.0
parameters:
  - name: userName
    import: core/users/username
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
---