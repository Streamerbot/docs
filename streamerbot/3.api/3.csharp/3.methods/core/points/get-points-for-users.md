---
name: GetPointsForUsers
title: GetPointsForUsers
description: Get the points of several users at once, by user name. Users that are not known have `0` points
version: 1.1.0
parameters:
  - name: userNames
    description: List of login names
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
---
