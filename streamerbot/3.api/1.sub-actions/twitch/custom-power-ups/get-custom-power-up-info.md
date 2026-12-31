---
title: Get Custom Power-Up Info
description: Get the details of a Twitch Custom Power-up
version: 1.1.0
parameters:
  - name: Custom Power-Up
    type: Select
    required: true
    description: Select the Custom Power-up
variables:
  - name: customPowerUp.id
    type: string
    description: Unique identifier of the Custom Power-up
  - name: customPowerUp.title
    type: string
    description: Title of the Custom Power-up
    value: Hydrate!
  - name: customPowerUp.prompt
    type: string
    description: Prompt shown to the viewer
    value: Make me take a sip of water
  - name: customPowerUp.bitsCost
    type: number
    description: Cost in Bits
    value: 100
  - name: customPowerUp.backgroundColor
    type: string
    description: Background color, in hex
    value: '#9147FF'
  - name: customPowerUp.enabled
    type: bool
    description: Whether the Custom Power-up is enabled
    value: True
  - name: customPowerUp.paused
    type: bool
    description: Whether the Custom Power-up is paused
    value: False
  - name: customPowerUp.inStock
    type: bool
    description: Whether the Custom Power-up can currently be redeemed
    value: True
  - name: customPowerUp.requiresUserInput
    type: bool
    description: Whether the viewer has to enter a text
    value: False
  - name: customPowerUp.isOurs
    type: bool
    description: Whether the Custom Power-up was created by Streamer.bot
    value: True
  - name: customPowerUp.group
    type: string
    description: Group of the Custom Power-up in Streamer.bot
  - name: customPowerUp.globalCooldown
    type: number
    description: Global cooldown in seconds, `-1` when off
    value: 60
  - name: customPowerUp.maxPerStream
    type: number
    description: Maximum redemptions per stream, `-1` when off
    value: -1
  - name: customPowerUp.maxPerUserPerStream
    type: number
    description: Maximum redemptions per user per stream, `-1` when off
    value: -1
csharpMethods:
  - TwitchGetCustomPowerUps
---
