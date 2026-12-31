---
title: Recording Changed
description: Triggers when the recording status has changed in Elgato Studio
version: 1.1.0
variables:
  - name: isRecording
    type: bool
    description: Whether Elgato Studio is recording
    value: True
  - name: isRecordingAllowed
    type: bool
    description: Whether a recording can be started
    value: True
  - name: recordingDurationSec
    type: number
    description: Duration of the recording, in seconds
    value: 125
  - name: recordingSizeBytes
    type: number
    description: Size of the recording, in bytes
    value: 73400320
  - name: usedDiskPercentage
    type: number
    description: Percentage of the disk that is used
    value: 42
---
