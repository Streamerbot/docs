---
name: SetYouTubeUserVar
title: SetYouTubeUserVar
description: Set a user variable of a YouTube user, by username. Does nothing if the user is not known to Streamer.bot
parameters:
  - name: userName
    import: core/users/username
  - name: varName
    import: core/globals/name
  - name: value
    description: The new value
  - name: persisted
    import: core/globals/persisted
---
