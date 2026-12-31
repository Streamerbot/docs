---
title: Input Device Updated
description: Triggers when an input device has been updated in Wave Link 3
version: 1.1.0
variables:
  - name: deviceId
    type: string
    description: Identifier of the input device
  - name: deviceName
    type: string
    description: Name of the input device
    value: Wave:3
  - name: deviceType
    type: string
    description: Type of the input device
  - name: gain
    type: number
    description: Current gain level
    value: 0.55
  - name: micPcMix
    type: number
    description: Current microphone/PC mix level
    value: 0
  - name: isMuted
    type: bool
    description: Indicates if the input device is muted
    value: False
---
