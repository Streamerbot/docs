---
title: Award Points to All
description: Award points to all users
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to award points for
  - name: Amount
    type: number
    required: true
    default: 0
    description: The amount of points to award to all users (supports variables)
  - name: Platform
    type: string
    description: The platform to award points for (leave blank for all platforms)
  - name: Only Award to Active Users
    type: checkbox
    description: If checked, it will only award points to active users
  - name: Apply User/Group Multipliers
    type: checkbox
    description: If checked, it will apply any user/group multipliers to the awarded points
variables:
  - name: success
    type: bool
    description: Were the points awarded?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist or the platform is invalid
    value: Invalid platform specified
  - name: awardedCount
    type: number
    description: Number of users that received points
    value: 25
  - name: points.id
    type: string
    description: Unique identifier of the point definition
    value: 3f0c8a52-6d1b-4c57-9c0e-2b7f1f3c9a10
  - name: points.name
    type: string
    description: Name of the point definition
    value: Point
  - name: points.pluralname
    type: string
    description: Plural name of the point definition
    value: Points
  - name: points.description
    type: string
    description: Description of the point definition
    value: Generic points for all users
csharpMethods:
  - AwardPointsToAll
---