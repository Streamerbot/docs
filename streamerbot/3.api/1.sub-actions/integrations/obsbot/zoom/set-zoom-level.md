---
title: Set Zoom Level
description: Set the zoom level of an OBSBOT camera
version: 1.1.0
parameters:
  - name: Device Slot
    type: Select
    required: true
    description: The camera to control. `Selected Device` follows the camera selected in OBSBOT Center
  - name: Zoom Level
    type: Text
    required: true
    default: 50
    description: Zoom level as a percentage. Supports `%variables%`
---
