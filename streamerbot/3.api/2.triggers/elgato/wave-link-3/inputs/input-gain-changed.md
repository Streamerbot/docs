---
title: Input Gain Changed
description: Triggers when the gain of an input device has changed in Wave Link 3
version: 1.1.0
variables:
  - name: deviceId
    type: string
    description: Identifier of the input device
  - name: deviceName
    type: string
    description: Name of the input device
    value: Wave:3
  - name: inputId
    type: string
    description: Identifier of the input on the device
  - name: oldGain
    type: number
    description: Gain level before the change
    value: 0.5
  - name: newGain
    type: number
    description: Gain level after the change
    value: 0.55
---
