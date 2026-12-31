---
title: Custom Power Up Redemption
description: Trigger for when a custom power-up has been used
version: 1.0.5
parameters:
  - name: Custom Power-up
    type: Select
    required: true
    description: |
      Select any or a specific custom powerup
variables:
  - name: redemptionId
    type: string
    description: Unique identifier of the redemption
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
  - name: customPowerUp.bitsCost
    type: number
    description: Cost in Bits
    value: 100
  - name: customPowerUp.backgroundColor
    type: string
    description: Background color, in hex
    value: '#9147FF'
  - name: customPowerUp.requiresUserInput
    type: bool
    description: Whether the viewer has to enter a text
    value: False
  - name: customPowerUp.group
    type: string
    description: Group of the Custom Power-up in Streamer.bot
  - name: counter
    type: number
    description: How often the Custom Power-up has been redeemed
    value: 12
  - name: userCounter
    type: number
    description: How often this user has redeemed the Custom Power-up
    value: 3
  - name: rawInput
    type: string
    description: The text entered by the viewer
  - name: rawInputEscaped
    type: string
    description: The text escaped
  - name: rawInputUrlEncoded
    type: string
    description: The text URL encoded
commonVariables:
  - TwitchBroadcaster
  - TwitchUser
---
