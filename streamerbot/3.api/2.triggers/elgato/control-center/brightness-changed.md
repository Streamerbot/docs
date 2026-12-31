---
title: Brightness Changed
description: Triggers when the brightness has changed in Elgato Control Center
version: 1.1.0
parameters:
  - name: Device
    type: Select
    default: Any
    description: Trigger for any device, or only for a specific device
variables:
  - name: deviceID
    type: string
    description: Unique identifier of the device
  - name: brightness
    type: number
    description: Brightness of the device
    value: 50
---
