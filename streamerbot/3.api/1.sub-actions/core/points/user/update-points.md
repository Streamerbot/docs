---
title: Update Points
description: Update the point balance for a specific user
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to update points for
  - name: User
    type: Select
    required: true
    default: None
    description: The username of the user you want to update points for (supports variables)
  - name: platform
    type: String
    required: true
    default: '%userType%'
    description: The platform of the user you want to update points for (supports variables)
  - name: Amount
    type: number
    required: true
    default: 0
    description: The amount of points to update (supports variables)
  - name: Apply User/Group Multipliers
    type: checkbox
    description: If checked, it will apply any user/group multipliers to the updated points
  - name: Destination Variable
    type: String
    required: false
    default: userPoints
    description: The argument variable name to store the users points after updating (supports variables)
variables:
  - name: success
    type: bool
    description: Were the points updated?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: <destinationVariable>
    type: number
    description: Points of the user after the change. The default variable name is `userPoints`
    value: 1500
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
  - UpdatePoints
  - UpdateBulkPoints
---