---
title: Present Viewers
description: Trigger for the Joystick.tv present viewers event
version: 1.1.0
variables:
  - name: isLive
    type: boolean
    description: Is the stream live?
    value: True
  - name: title
    type: string
    description: The title of the stream
    value: My awesome stream
  - name: viewerCount
    type: number
    description: The number of viewers currently in the stream
    value: 69
  - name: startedAt
    type: DateTime
    description: The date and time when the stream started
    value: 12/30/2026 7:00:00 PM
  - name: users
    type: List<Dictionary<string,object>>
    description: A C# accessible list of users currently in the stream
    children:
      - name: userId
        type: string
        description: The unique identifier of the user
        value: joystickuser123
      - name: userLogin
        type: string
        description: The login name of the user
        value: joystickuser123
      - name: userName
        type: string
        description: The display name of the user
        value: JoystickUser123
      - name: role
        type: number
        description: The role of the user<br>1=`Viewer`, 2=`VIP`, 3=`Moderator`, 4=`Broadcaster`
        value: 1
      - name: isSubscribed
        type: boolean
        description: Is the user a subscriber?
        value: True
commonVariables:
  - JoystickTvBroadcaster
---

## Notes
This trigger has to be enabled in `Platforms > Joystick.tv > Present Viewers`, where you can also set the interval. The default is `5` minutes.
