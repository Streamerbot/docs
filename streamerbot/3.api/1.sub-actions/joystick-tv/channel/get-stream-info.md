---
title: Get Stream Info
description: Get information about your Joystick.tv stream
version: 1.1.0
variables:
  - name: getStreamInfoResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
  - name: stream.channelId
    type: string
    description: Unique identifier of your channel
  - name: stream.isLive
    type: bool
    description: Whether the stream is live
    value: True
  - name: stream.title
    type: string
    description: Title of the stream
    value: My awesome stream
  - name: stream.viewCount
    type: number
    description: Number of viewers
    value: 69
  - name: stream.onlinePhotoUrl
    type: string
    description: Image shown while the stream is online
  - name: stream.offlinePhotoUrl
    type: string
    description: Image shown while the stream is offline
  - name: stream.liveAt
    type: DateTime
    description: When the stream went live
    value: 12/30/2026 7:00:00 PM
  - name: stream.tagCount
    type: number
    description: Number of tags
    value: 2
  - name: stream.tags
    type: string
    description: Comma-delimited list of the tags
    value: chatting, gaming
  - name: stream.tag#
    type: string
    description: The tag at the given index, starting at `0`
    value: chatting
  - name: viewerCount
    type: number
    description: Number of viewers
    value: 69
  - name: followerCount
    type: number
    description: Number of followers
    value: 1337
  - name: subscriberCount
    type: number
    description: Number of subscribers
    value: 42
---
