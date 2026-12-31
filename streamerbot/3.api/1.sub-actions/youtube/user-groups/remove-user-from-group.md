---
title: Remove User from Group
description: Remove a YouTube user from a group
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
  - name: removeResult
    type: boolean
    description: Was the user removed from the group?
    value: True
---
