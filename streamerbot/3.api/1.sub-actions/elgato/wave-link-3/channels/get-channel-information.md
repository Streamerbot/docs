---
title: Get Channel Information
description: Retrieve information about an audio channel
version: 1.1.0
parameters:
  - name: Channel
    type: Select
    required: true
    description: Audio channel you want to obtain the current information for
variables:
  - name: waveLinkChannelId
    type: string
    description: Identifier of the channel
    value: PCM_OUT_00_V_00_SD1
  - name: waveLinkChannelName
    type: string
    description: Name of the channel
    value: System
  - name: waveLinkChannelVolume
    type: number
    description: Current volume level of the channel
    value: 1
  - name: waveLinkChannelMuted
    type: bool
    description: Indicates if the channel is muted
    value: False
  - name: waveLinkChannelLevel
    type: number
    description: Current volume level of the channel
    value: 1
  - name: waveLinkChannelEffectsCount
    type: number
    description: Number of effects applied to the channel
    value: 1
  - name: waveLinkChannelEffect.#.id
    type: string
    description: Identifier of the effect at the given index, starting at `0`
  - name: waveLinkChannelEffect.#.name
    type: string
    description: Name of the effect at the given index, starting at `0`
  - name: waveLinkChannelEffect.#.isEnabled
    type: bool
    description: Indicates if the effect at the given index is enabled, starting at `0`
    value: True
  - name: waveLinkChannelMixesCount
    type: number
    description: Number of mixes the channel is part of
    value: 2
  - name: waveLinkChannelMix.#.id
    type: string
    description: Identifier of the mix at the given index, starting at `0`
    value: PCM_IN_01_V_00_SD1
  - name: waveLinkChannelMix.#.name
    type: string
    description: Name of the mix at the given index, starting at `0`
    value: Stream Mix
  - name: waveLinkChannelMix.#.level
    type: number
    description: Volume level of the channel in the mix at the given index, starting at `0`
    value: 1
  - name: waveLinkChannelMix.#.muted
    type: bool
    description: Indicates if the channel is muted in the mix at the given index, starting at `0`
    value: False
  - name: waveLinkChannelMix<MixName>Level
    type: number
    description: Volume level of the channel in the named mix. Spaces are removed from the name, such as `waveLinkChannelMixStreamMixLevel`
    value: 1
  - name: waveLinkChannelMix<MixName>Muted
    type: bool
    description: Indicates if the channel is muted in the named mix. Spaces are removed from the name, such as `waveLinkChannelMixStreamMixMuted`
    value: False
---
