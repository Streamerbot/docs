---
name: IncrementOrCreateYouTubeUsersVarById
title: IncrementOrCreateYouTubeUsersVarById
description: |
  Increments the values of YouTube user variables for a list of user IDs.
  If a variable does not exist for a user, a new one is created.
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
