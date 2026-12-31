---
title: Get User List
description: Get a list of your Joystick.tv moderators or subscribers
version: 1.1.0
parameters:
  - name: List
    type: Select
    required: true
    default: Moderators
    description: The list to get
    options:
      - value: Moderators
        description: Your moderators, including yourself
      - value: Subscribers
        description: Your subscribers
variables:
  - name: userListType
    type: string
    description: The list that was requested, `moderators` or `subscribers`
    value: moderators
  - name: userListCount
    type: number
    description: Number of users in the list
    value: 2
  - name: userList#
    type: string
    description: Display name of the user at the given index, starting at `0`
    value: JoystickUser123
  - name: userListId#
    type: string
    description: Unique identifier of the user at the given index, starting at `0`
    value: joystickuser123
---
