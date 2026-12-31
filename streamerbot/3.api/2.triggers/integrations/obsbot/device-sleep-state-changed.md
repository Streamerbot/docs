---
title: Device Sleep State Changed
description: Triggers when an OBSBOT camera has gone to sleep or woken up
version: 1.1.0
variables:
  - name: deviceName
    type: string
    description: Name of the camera
    value: OBSBOT Tiny 2
  - name: slot
    type: number
    description: Slot of the camera in OBSBOT Center
    value: 1
  - name: isSleeping
    type: bool
    description: Whether the camera is asleep
    value: True
---
