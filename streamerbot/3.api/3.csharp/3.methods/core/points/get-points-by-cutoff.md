---
name: GetPointsByCutoff
title: GetPointsByCutoff
description: Get all users with at least, or at most, a number of points
version: 1.1.0
parameters:
  - name: pointId
    import: core/points/point-id
  - name: cutoffValue
    type: number
    description: The number of points to compare with
  - name: greaterThan
    type: boolean
    description: |
      - `true` - Get users with this many points or more
      - `false` - Get users with this many points or fewer
    default: true
---
