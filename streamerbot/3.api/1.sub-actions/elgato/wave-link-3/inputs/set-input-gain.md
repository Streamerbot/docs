---
title: Set Input Gain
description: Sets the gain of a specific audio input device
version: 1.1.0
parameters:
  - name: Input Device
    type: Select
    required: true
    description: Audio input device you want to affect
  - name: Gain
    type: Text
    required: true
    description: Gain in dB. The allowed range depends on the input device. Supports `%variables%`
---
