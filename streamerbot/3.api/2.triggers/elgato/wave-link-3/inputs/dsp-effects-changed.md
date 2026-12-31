---
title: DSP Effects Changed
description: Triggers when DSP effects have changed in Wave Link 3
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
  - name: dspEffect.id
    type: string
    description: Identifier of the DSP effect
  - name: dspEffect.name
    type: string
    description: Name of the DSP effect
  - name: dspEffect.isEnabled
    type: bool
    description: Indicates if the DSP effect is enabled
    value: True
---
