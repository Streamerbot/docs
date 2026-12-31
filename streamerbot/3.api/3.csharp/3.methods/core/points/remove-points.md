---
name: RemovePoints
title: RemovePoints
description: Remove points from a user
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
