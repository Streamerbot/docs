---
name: UpdatePoints
title: UpdatePoints
description: Change the points of a user. Use a negative amount to remove points
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
  - name: amount
    type: number
    description: Number of points
  - name: useMultipliers
    import: core/points/use-multipliers
---
