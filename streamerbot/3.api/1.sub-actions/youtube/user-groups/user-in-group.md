---
title: User in Group
description: Check if a YouTube user is a member of a given group
version: 0.2.3
parameters:
  - name: User Login
    type: String
    required: true
    description: Enter a user name, or a variable like `%userName%`
  - name: Group Name
    type: String
    required: true
    description: Enter a group name, or a variable
variables:
  - name: inGroup
    type: boolean
    description: Is the user in the group?
    value: True
  - name: foundUser
    type: string
    description: The display name of the user
  - name: foundUserName
    type: string
    description: The name of the user
  - name: foundUserId
    type: string
    description: The user ID of the user
  - name: foundUserType
    type: string
    description: The platform of the user
    value: youtube
---
