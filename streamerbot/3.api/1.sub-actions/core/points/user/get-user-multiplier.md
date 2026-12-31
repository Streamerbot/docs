---
title: Get User Multiplier
description: Retrieve the multiplier for a specific user
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to retrieve the multiplier for
  - name: User
    type: Select
    required: true
    default: None
    description: The username of the user you want to retrieve the multiplier for (supports variables)
  - name: platform
    type: String
    required: true
    default: '%userType%'
    description: The platform of the user you want to retrieve the multiplier for (supports variables)
  - name: Destination Variable
    type: String
    required: false
    default: userMultiplier
    description: The argument variable name to store the effective multiplier value (supports variables)
variables:
  - name: success
    type: bool
    description: Was the user found?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: <destinationVariable>
    type: number
    description: Multiplier of the user. The default variable name is `userMultiplier`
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
  - GetUserMultiplier
---