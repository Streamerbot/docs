---
title: Set Sleep State
description: Wake up an OBSBOT camera or put it to sleep
version: 1.1.0
parameters:
  - name: Device Slot
    type: Select
    required: true
    description: The camera to control. `Selected Device` follows the camera selected in OBSBOT Center
  - name: State
    type: Select
    required: true
    default: Awake
    description: The state to set
    options:
      - value: Awake
        description: Wake up the camera
      - value: Sleep
        description: Put the camera to sleep
      - value: Toggle
        description: Switch between the two states
---
