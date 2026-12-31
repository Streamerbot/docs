---
name: UnsetYouTubeUserVar
title: UnsetYouTubeUserVar
description: Delete a user variable of a YouTube user, by username. Does nothing if the user is not known to Streamer.bot
parameters:
  - name: userName
    import: core/users/username
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
---
