---
name: SetPoints
title: SetPoints
description: Set the points of a user to a specific amount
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
---
