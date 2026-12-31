---
title: Channel Updated
description: Triggers when a channel has been updated in Wave Link 3
version: 1.1.0
variables:
  - name: channelId
    type: string
    description: Identifier of the channel
    value: PCM_OUT_00_V_00_SD1
  - name: channelName
    type: string
    description: Name of the channel
    value: System
  - name: volume
    type: number
    description: Current volume level of the channel
    value: 1
  - name: level
    type: number
    description: Current volume level of the channel
    value: 1
  - name: isMuted
    type: bool
    description: Indicates if the channel is muted
    value: False
  - name: effectsCount
    type: number
    description: Number of effects applied to the channel
    value: 0
---
