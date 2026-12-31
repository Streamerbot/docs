---
name: TransferPoints
title: TransferPoints
description: Move points from one user to another user on the same platform. Returns `true` if the points were moved
version: 1.1.0
parameters:
  - name: sourceUserName
    description: Login name of the user to take the points from
  - name: destUserName
    description: Login name of the user to give the points to
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
  - name: amount
    type: number
    description: Number of points
---
