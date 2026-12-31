---
title: Channel Volume Changed
description: Triggers when a channel volume has changed in Wave Link 3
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
  - name: oldVolume
    type: number
    description: Volume level before the change
    value: 0.8
  - name: newVolume
    type: number
    description: Volume level after the change
    value: 1
---
