---
title: Temperature Changed
description: Triggers when the temperature of a device in Elgato Control Center has changed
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
  - name: temperature
    type: number
    description: Color temperature of the device
---
