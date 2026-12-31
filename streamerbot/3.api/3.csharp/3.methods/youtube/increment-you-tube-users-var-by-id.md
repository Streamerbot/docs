---
name: IncrementYouTubeUsersVarById
title: IncrementYouTubeUsersVarById
description: | 
  Increments the values of YouTube user variables for a list of user IDs.
  Will only increment if variable exists
version: 0.2.4
parameters:
  - name: userIds
    description: The IDs of the users
  - name: varName
    import: core/globals/name
  - name: value
    description: The amount to add
  - name: persisted
    import: core/globals/persisted
---
