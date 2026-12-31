---
name: HasPoints
title: HasPoints
description: Check whether a user has at least the given number of points
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
  - name: cost
    type: number
    description: Number of points the user needs
---
