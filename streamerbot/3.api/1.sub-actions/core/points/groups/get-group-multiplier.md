---
title: Get Group Multiplier
description: Fetch the multiplier for a specific group
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to fetch the group multiplier for
  - name: Group
    type: Select
    required: true
    default: None
    description: Choose the group you want to fetch the multiplier for (supports variables)
  - name: Destination Variable
    type: string
    description: The variable to store the fetched group multiplier
variables:
  - name: success
    type: bool
    description: Does the group have a multiplier for this point definition?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: groupName
    type: string
    description: Name of the group
    value: VIPs
  - name: <destinationVariable>
    type: number
    description: Multiplier of the group, or `0` if there is none. The default variable name is `groupMultiplier`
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
  - GetGroupMultiplier
---