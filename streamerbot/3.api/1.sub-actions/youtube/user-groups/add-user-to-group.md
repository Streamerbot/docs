---
title: Add User to Group
description: Add a YouTube user to a group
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
  - name: addResult
    type: boolean
    description: Was the user added to the group?
    value: True
---
