---
title: Get User Info for Target
description: Get information about a Joystick.tv user
version: 1.1.0
parameters:
  - name: User Login
    type: Text
    required: true
    description: Login name of the user. Supports `%variables%`
variables:
  - name: addTargetResult
    type: bool
    description: Whether the user was found
    value: True
  - name: targetUser
    type: string
    description: Display name of the user
    value: JoystickUser123
  - name: targetUserName
    type: string
    description: Login name of the user
    value: joystickuser123
  - name: targetUserId
    type: string
    description: Unique identifier of the user
    value: joystickuser123
  - name: targetUserType
    type: string
    description: Streaming service of the user
    value: joysticktv
  - name: targetUserPlatform
    type: string
    description: Streaming service of the user
    value: joysticktv
  - name: targetIsBroadcaster
    type: bool
    description: Whether the user is the broadcaster
    value: False
  - name: targetIsSubscribed
    type: bool
    description: Whether the user is a subscriber
    value: True
  - name: targetIsModerator
    type: bool
    description: Whether the user is a moderator
    value: False
  - name: targetTokensTipped
    type: number
    description: Tokens the user has tipped, as seen by Streamer.bot
    value: 250
  - name: targetChatColor
    type: string
    description: Color of the user in chat
  - name: targetUserProfileImageUrl
    type: string
    description: Profile image, only available for the broadcaster
  - name: targetIsPresent
    type: bool
    description: Whether the user is currently in the stream
    value: True
---

::note
Joystick.tv has no user lookup. Only users that Streamer.bot has seen in chat, or that are in your subscriber or moderator list, can be found
::
