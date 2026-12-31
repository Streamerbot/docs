---
title: Get Input Device Information
description: Retrieve information about an audio input device
version: 1.1.0
parameters:
  - name: Input Device
    type: Select
    required: true
    description: Audio input device you want to obtain the current information for
variables:
  - name: waveLinkInputDeviceId
    type: string
    description: Identifier of the input device
    value: '{0.0.1.00000000}.{96e65e84-0aaf-4b18-8f69-3da2d478b3d4}'
  - name: waveLinkInputDeviceName
    type: string
    description: Name of the input device
    value: Microphone (2- Realtek USB2.0 Audio)
  - name: waveLinkInputInputId
    type: string
    description: Identifier of the input on the device
    value: '{0.0.1.00000000}.{96e65e84-0aaf-4b18-8f69-3da2d478b3d4}'
  - name: waveLinkInputInputName
    type: string
    description: Name of the input on the device
    value: Microphone (2- Realtek USB2.0 Audio)
  - name: waveLinkInputDeviceType
    type: string
    description: Type of the input device
    value: thirdParty
  - name: waveLinkInputDeviceGain
    type: number
    description: Current gain level of the input device
    value: 0.5541552
  - name: waveLinkInputDeviceMuted
    type: bool
    description: Indicates if the input device is muted
    value: False
  - name: waveLinkInputDeviceMicPcMix
    type: number
    description: Current microphone/PC mix level of the input device
    value: 0
  - name: wavelinkInput.hardwareEffects.#.id
    type: string
    description: Identifier of the DSP effect at the given index, starting at `0`
  - name: wavelinkInput.hardwareEffects.#.name
    type: string
    description: Name of the DSP effect at the given index, starting at `0`. Also available with the effect's id in place of the index
  - name: wavelinkInput.hardwareEffects.#.isEnabled
    type: bool
    description: Indicates if the DSP effect at the given index is enabled, starting at `0`. Also available with the effect's id in place of the index
    value: True
  - name: wavelinkInput.effects.#.id
    type: string
    description: Identifier of the software effect at the given index, starting at `0`
  - name: wavelinkInput.effects.#.name
    type: string
    description: Name of the software effect at the given index, starting at `0`
  - name: wavelinkInput.effects.#.isEnabled
    type: bool
    description: Indicates if the software effect at the given index is enabled, starting at `0`
    value: True
  - name: waveLinkInputChannelCount
    type: number
    description: Number of channels linked to the input device
    value: 1
  - name: waveLinkInputChannelId
    type: string
    description: Identifier of the first linked channel
  - name: waveLinkInputChannelName
    type: string
    description: Name of the first linked channel
  - name: waveLinkInputChannelVolume
    type: number
    description: Current volume level of the first linked channel
    value: 0
  - name: waveLinkInputChannelMuted
    type: bool
    description: Indicates if the first linked channel is muted
    value: False
  - name: waveLinkInputChannel.#.id
    type: string
    description: Identifier of the linked channel at the given index, starting at `0`
  - name: waveLinkInputChannel.#.name
    type: string
    description: Name of the linked channel at the given index, starting at `0`
  - name: waveLinkInputChannel.#.type
    type: string
    description: Type of the linked channel at the given index, starting at `0`
  - name: waveLinkInputChannel.#.volume
    type: number
    description: Volume level of the linked channel at the given index, starting at `0`
    value: 1
  - name: waveLinkInputChannel.#.muted
    type: bool
    description: Indicates if the linked channel at the given index is muted, starting at `0`
    value: False
---
