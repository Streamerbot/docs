---
name: SetKickUsersVarById
title: SetKickUsersVarById
description: Sets the value of a specific user Kick variable for a list of users by their IDs
version: 1.0.0
parameters:
  - name: userIds
    description: The IDs of the users
  - name: varName
    import: core/globals/name
  - name: value
    description: The new value
  - name: persisted
    import: core/globals/persisted
---
