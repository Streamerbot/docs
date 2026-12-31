---
title: Move Gimbal Right
description: Move the gimbal of an OBSBOT camera right
version: 1.1.0
parameters:
  - name: Device Slot
    type: Select
    required: true
    description: The camera to control. `Selected Device` follows the camera selected in OBSBOT Center
  - name: Speed
    type: Number
    required: true
    default: 50
    description: Speed of the movement, from `1` to `100`
  - name: Duration (ms)
    type: Number
    required: true
    default: 500
    description: |
      How long to move for, in milliseconds. The action waits until the movement is done

      Use `0` to keep moving until [Stop Gimbal](/api/sub-actions/integrations/obsbot/gimbal/stop-gimbal) is used or the camera reaches its limit
---
