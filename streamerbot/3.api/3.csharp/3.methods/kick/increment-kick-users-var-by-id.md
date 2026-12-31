---
name: IncrementKickUsersVarById
title: IncrementKickUsersVarById
description: Increase a user variable for several Kick users, by user ID. Users who do not have the variable yet are skipped
version: 1.0.0
parameters:
  - name: userIds
    description: The IDs of the users
  - name: varName
    import: core/globals/name
  - name: value
    description: How much to add to the variable
  - name: persisted
    import: core/globals/persisted
---
