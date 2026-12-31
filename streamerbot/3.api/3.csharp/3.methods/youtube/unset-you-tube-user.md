---
name: UnsetYouTubeUser
title: UnsetYouTubeUser
description: Delete all user variables of a YouTube user, by username. Does nothing if the user is not known to Streamer.bot
parameters:
  - name: userName
    import: core/users/username
  - name: persisted
    import: core/globals/persisted
---
