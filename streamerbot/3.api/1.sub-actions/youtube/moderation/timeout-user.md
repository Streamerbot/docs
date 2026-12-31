---
title: Timeout User
description: Timeout a YouTube user
version: 0.2.4
parameters:
  - name: Broadcast
    type: Select
    required: true
    default: All
    description: |
      Select which broadcast to apply the timeout to

      - `All`: every monitored broadcast
      - `Latest`: the latest monitored broadcast
      - `From Variable`: the broadcast in the `broadcast.id` variable
  - name: User Id
    type: Text
    required: true
    description: The user's ID, or a variable such as `%userId%`. A user name does not work
  - name: Duration
    type: Text
    required: true
    description: The length of the timeout, in seconds. Supports `%variables%`
variables:
  - name: timedOutUser
    type: string
    description: Display name of the timedout user
  - name: timedOutUserName
    type: string
    description: Login name of the timedout user
  - name: timedOutUserId
    type: string
    description: ID of the timedout user
  - name: timedOutUserType
    type: string
    description: Platform of the timedout user
    value: youtube
  - name: timeoutResult
    type: boolean
    description: Indicator whether the timeout was successful or not
    value: True/False
csharpMethods:
  - YouTubeTimeoutUserById
  - YouTubeTimeoutUserByName
---
