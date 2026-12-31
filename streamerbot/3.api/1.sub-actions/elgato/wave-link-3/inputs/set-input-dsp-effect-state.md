---
title: Set Input DSP Effect State
description: Set the state of a DSP effect on an audio input device
version: 1.1.0
parameters:
  - name: Input Device
    type: Select
    required: true
    description: Audio input device you want to affect
  - name: DSP Effect
    type: Select
    required: true
    description: DSP effect of the input device, such as Clipguard or the low cut filter. The list depends on what the device supports
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      Effect State
      Options: `Enabled`, `Disabled`, `Toggle`
---
