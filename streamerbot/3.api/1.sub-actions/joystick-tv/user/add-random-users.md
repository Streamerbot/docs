---
title: Add Random Users
description: Pick one or more random Joystick.tv users
version: 1.1.0
parameters:
  - name: Count
    type: Text
    required: true
    description: Number of users to pick. Supports `%variables%`
  - name: Present Only
    type: Toggle
    default: true
    description: Only pick from the users currently in the stream
  - name: Groups
    type: Select
    description: Exclude the users in the selected groups, or only include them
variables:
  - name: randomUser#
    type: string
    description: Display name of the user at the given index, starting at `0`
    value: JoystickUser123
  - name: randomUserName#
    type: string
    description: Login name of the user at the given index, starting at `0`
    value: joystickuser123
  - name: randomUserId#
    type: string
    description: Unique identifier of the user at the given index, starting at `0`
    value: joystickuser123
  - name: randomUserType#
    type: string
    description: Streaming service of the user at the given index, starting at `0`
    value: joysticktv
---
