---
title: Set Group Multiplier
description: Set the multiplier for a specific group
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to set the group multiplier for
  - name: Group
    type: Select
    required: true
    default: None
    description: Choose the group you want to set the multiplier for (supports variables)
  - name: Multiplier
    type: number
    required: true
    default: 1.0
    description: The multiplier for the selected group (supports variables)
variables:
  - name: success
    type: bool
    description: Was the multiplier set?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist, or the group or multiplier is invalid
    value: Invalid multiplier value
  - name: groupName
    type: string
    description: Name of the group
    value: VIPs
  - name: multiplier
    type: number
    description: The multiplier that was set
    value: 1.5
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
  - SetGroupMultiplier
---