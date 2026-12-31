---
title: Set Brightness
description: Set the brightness of the selected device in Elgato Control Center
version: 1.1.0
parameters:
  - name: Device
    type: Select
    required: true
    description: Device to set the brightness for
  - name: Brightness
    type: number
    required: true
    description: Brightness level for the device
    minimum: 0
    maximum: 100
---