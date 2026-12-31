---
title: Get Recording Info
description: Retrieve information about the current recording in Elgato Studio
version: 1.1.0
variables:
  - name: elgatoStudioIsRecording
    type: bool
    description: Whether Elgato Studio is recording
    value: True
  - name: elgatoStudioIsRecordingAllowed
    type: bool
    description: Whether a recording can be started
    value: True
  - name: elgatoStudioRecordingDurationSec
    type: number
    description: Duration of the recording, in seconds
    value: 125
  - name: elgatoStudioRecordingSizeBytes
    type: number
    description: Size of the recording, in bytes
    value: 73400320
  - name: elgatoStudioUsedDiskPercentage
    type: number
    description: Percentage of the disk that is used
    value: 42
---
