---
name: UnsetYouTubeUserVarById
title: UnsetYouTubeUserVarById
description: Delete a user variable of a YouTube user, by user ID
version: 0.2.0
parameters:
  - name: userId
    import: core/users/id
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
---
