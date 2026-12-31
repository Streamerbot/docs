---
title: Device Renamed
description: Triggers when a device in Elgato Control Center is renamed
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
  - name: name
    type: string
    description: Name of the device
    value: Key Light
---
