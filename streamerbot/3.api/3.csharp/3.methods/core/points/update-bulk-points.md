---
name: UpdateBulkPoints
title: UpdateBulkPoints
description: Change the points of several users at once
version: 1.1.0
parameters:
  - name: userNames
    description: List of the **user IDs** to update, not their login names
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
  - name: pointsDelta
    type: number
    description: Number of points to add. Use a negative number to remove points
---
