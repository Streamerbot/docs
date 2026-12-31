---
title: Ban User
description: Ban a YouTube user
parameters:
  - name: Broadcast
    type: Select
    required: true
    default: All
    description: |
      Select which broadcast to apply the ban to

      - `All`: every monitored broadcast
      - `Latest`: the latest monitored broadcast
      - `From Variable`: the broadcast in the `broadcast.id` variable
  - name: User Id
    type: Text
    required: true
    description: The user's ID, or a variable such as `%userId%`. A user name does not work
variables:
  - name: bannedUser
    type: string
    description: Display name of the banned user
  - name: bannedUserName
    type: string
    description: Login name of the banned user
  - name: bannedUserId
    type: string
    description: User ID of the banned user
  - name: bannedUserType
    type: string
    description: Platform of the banned user
    value: youtube
  - name: banResult
    type: boolean
    description: Indicator whether the ban was successful or not
    value: True/False
csharpMethods:
  - YouTubeBanUserById
  - YouTubeBanUserByName
---
