---
name: SetGroupMultiplier
title: SetGroupMultiplier
description: Set the points multiplier of a group
version: 1.1.0
parameters:
  - name: pointId
    import: core/points/point-id
  - name: groupName
    import: core/users/group-name
  - name: multiplier
    type: number
    description: The multiplier, such as `1.5`
---
