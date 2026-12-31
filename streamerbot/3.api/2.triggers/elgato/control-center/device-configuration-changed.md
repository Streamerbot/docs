---
title: Device Configuration Changed
description: Triggers when the configuration of a device in Elgato Control Center has changed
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
  - name: 'on'
    type: bool
    description: Whether the device is on
    value: True
  - name: brightness
    type: number
    description: Brightness of the device
    value: 50
  - name: temperature
    type: number
    description: Color temperature of the device
---
