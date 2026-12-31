---
title: Play Random Sound
description: Play a random sound from Wave Link
version: 1.1.0
parameters:
  - name: Pick From
    type: Select
    required: true
    description: Pick from all of your sounds, or only from a specific category
variables:
  - name: waveLinkSoundId
    type: string
    description: Identifier of the sound that was played
  - name: waveLinkSoundName
    type: string
    description: Name of the sound that was played
    value: Airhorn
---
