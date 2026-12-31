---
name: AwardPointsToGroup
title: AwardPointsToGroup
description: Give points to every user in a group. Returns the number of users who got points
version: 1.1.0
parameters:
  - name: groupName
    import: core/users/group-name
  - name: pointId
    import: core/points/point-id
  - name: amount
    type: number
    description: Number of points
  - name: useMultipliers
    import: core/points/use-multipliers
---
