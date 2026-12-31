---
name: UnsetKickUser
title: UnsetKickUser
description: Delete all user variables of a Kick user, by username. Does nothing if the user is not known to Streamer.bot
version: 1.0.0
parameters:
  - name: userName
    import: core/users/username
  - name: persisted
    import: core/globals/persisted
---
