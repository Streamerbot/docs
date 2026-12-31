---
title: Recording Finished
description: Triggers when a recording in Elgato Studio has finished
version: 1.1.0
variables:
  - name: fileName
    type: string
    description: File name of the recording
  - name: itemType
    type: string
    description: Type of the item
  - name: thumbnailData
    type: string
    description: Image data of the thumbnail
  - name: thumbnailWidth
    type: number
    description: Width of the thumbnail
  - name: thumbnailHeight
    type: number
    description: Height of the thumbnail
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
