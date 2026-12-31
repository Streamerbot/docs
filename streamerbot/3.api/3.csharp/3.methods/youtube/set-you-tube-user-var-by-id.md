---
name: SetYouTubeUserVarById
title: SetYouTubeUserVarById
description: Set a user variable of a YouTube user, by user ID
version: 0.2.0
parameters:
  - name: userId
    import: core/users/id
  - name: varName
    import: core/globals/name
  - name: value
    description: The new value
  - name: persisted
    import: core/globals/persisted
---
