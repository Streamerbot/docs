---
title: Check Points
description: Check the points of a specific user
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to check points for
  - name: User
    type: Select
    required: true
    default: None
    description: The username of the user you want to check points for (supports variables)
  - name: platform
    type: String
    required: true
    default: '%userType%'
    description: The platform of the user you want to check points for (supports variables)
  - name: Required Amount
    type: number
    required: true
    default: 0
    description: The minimum amount of points to check for (supports variables)
  - name: Break Action of Failure
    type: checkbox
    default: true
    description: If checked, it will break the action chain if the point check fails
  - name: Destination Variable
    type: String
    required: false
    default: userPoints
    description: The argument variable name to store the users points after awarding (supports variables)
variables:
  - name: success
    type: bool
    description: Does the user have at least the required amount?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: <destinationVariable>
    type: number
    description: Points of the user. The default variable name is `userPoints`
    value: 1500
  - name: <destinationVariable>.rank
    type: number
    description: Rank of the user for this point definition
    value: 3
  - name: <destinationVariable>.lastUpdated
    type: DateTime
    description: When the points of the user last changed
    value: 12/1/2026 8:00:00 PM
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
  - GetPoints
---