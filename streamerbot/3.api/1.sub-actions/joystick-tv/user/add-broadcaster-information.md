---
title: Add Broadcaster Information
description: Add information about your Joystick.tv channel to the current action
version: 1.1.0
variables:
  - name: broadcastUser
    type: string
    description: Display name of the broadcaster
    value: JoystickUser123
  - name: broadcastUserName
    type: string
    description: Login name of the broadcaster
    value: joystickuser123
  - name: broadcastUserId
    type: string
    description: Channel ID of the broadcaster
  - name: broadcastUserType
    type: string
    description: Streaming service of the broadcaster
    value: joysticktv
  - name: broadcasterProfileUrl
    type: string
    description: Profile image of the broadcaster
  - name: broadcasterIsLive
    type: bool
    description: Whether the stream is live
    value: True
  - name: broadcasterChannel.title
    type: string
    description: Title of the stream
    value: My awesome stream
  - name: broadcasterChannel.tags
    type: string
    description: Comma-delimited list of the tags of the stream
    value: chatting, gaming
  - name: broadcasterChannel.viewerCount
    type: number
    description: Number of viewers
    value: 69
  - name: broadcasterChannel.followerCount
    type: number
    description: Number of followers
    value: 1337
  - name: broadcasterChannel.subscriberCount
    type: number
    description: Number of subscribers
    value: 42
csharpMethods:
  - JoystickTvGetBroadcaster
---
