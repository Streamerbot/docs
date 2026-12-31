---
name: GetUserMultiplier
title: GetUserMultiplier
description: Get the points multiplier that applies to a user. Returns `1` if there is none
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: platform
    import: core/platform
  - name: pointId
    import: core/points/point-id
---
