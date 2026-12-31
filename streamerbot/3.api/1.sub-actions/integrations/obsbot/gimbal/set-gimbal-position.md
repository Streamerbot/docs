---
title: Set Gimbal Position
description: Move the gimbal of an OBSBOT camera to a specific position
version: 1.1.0
parameters:
  - name: Device Slot
    type: Select
    required: true
    description: The camera to control. `Selected Device` follows the camera selected in OBSBOT Center
  - name: Speed
    type: Text
    required: true
    default: 30
    description: Speed of the movement. Supports `%variables%`
  - name: Pan
    type: Text
    required: true
    default: 0
    description: Pan position. Supports `%variables%`
  - name: Tilt
    type: Text
    required: true
    default: 0
    description: Tilt position. Supports `%variables%`
---

::tip
Use the `Get Current` button to fill in the current position of the camera
::
