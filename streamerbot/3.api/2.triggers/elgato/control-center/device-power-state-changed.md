---
title: Device Power State Changed
description: Triggers when the power state of a device in Elgato Control Center has changed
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
---
