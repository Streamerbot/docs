---
title: Transfer Points
description: Transfer points from one user to another
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to transfer points for
  - name: Source User
    type: Select
    required: true
    default: None
    description: The username of the user you want to transfer points from (supports variables)
  - name: Source Platform
    type: String
    required: true
    default: '%userType%'
    description: The platform of the user you want to transfer points from (supports variables)
  - name: Target User
    type: Select
    required: true
    default: None
    description: The username of the user you want to transfer points to (supports variables)
  - name: Target Platform
    type: String
    required: true
    default: '%userType%'
    description: The platform of the user you want to transfer points to (supports variables)
  - name: Amount
    type: number
    required: true
    default: 0
    description: The amount of points to transfer (supports variables)
  - name: Base Variable Name
    type: String
    required: false
    default: userPoints
    description: Outputs '%(variableName)Source%' and '%(variableName)Target%' with the users points after the transfer (supports variables)
variables:
  - name: success
    type: bool
    description: Were the points transferred?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: <baseVariableName>Source
    type: number
    description: Points of the source user after the transfer. The default base name is `userPoints`
    value: 900
  - name: <baseVariableName>Target
    type: number
    description: Points of the target user after the transfer. The default base name is `userPoints`
    value: 1100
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
  - TransferPoints
---