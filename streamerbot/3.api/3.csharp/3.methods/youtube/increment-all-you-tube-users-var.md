---
name: IncrementAllYouTubeUsersVar
title: IncrementAllYouTubeUsersVar
description: Increments the value of a specific user global variable for all YouTube users
version: 0.2.4
parameters:
  - name: varName
    import: core/globals/name
  - name: value
    description: The amount to add
  - name: persisted
    import: core/globals/persisted
---
