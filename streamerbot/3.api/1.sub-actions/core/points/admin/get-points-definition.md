---
title: Get Points Definition
description: Fetch the current points definition for a specific point
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to fetch
  - name: Destination Variable
    type: string
    description: The variable to store the fetched points definition
variables:
  - name: success
    type: bool
    description: Only set to `False` when the point definition does not exist
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: <destinationVariable>
    type: string
    description: Name of the point definition. The default variable name is `pointName`
    value: Point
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
  - GetPointDefinition
  - GetPointDefinitions
---