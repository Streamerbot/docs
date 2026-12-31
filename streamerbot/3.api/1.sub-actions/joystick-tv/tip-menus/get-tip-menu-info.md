---
title: Get Tip Menu Info
description: Get information about a Joystick.tv tip menu and its items
version: 1.1.0
parameters:
  - name: Tip Menu
    type: Select
    required: true
    description: Title or id of the tip menu. Supports `%variables%`
variables:
  - name: getTipMenuInfoResult
    type: bool
    description: Whether the tip menu was found
    value: True
  - name: tipMenu.id
    type: string
    description: Unique identifier of the tip menu
  - name: tipMenu.title
    type: string
    description: Title of the tip menu
    value: Main Menu
  - name: tipMenu.isActive
    type: bool
    description: Whether the tip menu is enabled
    value: True
  - name: tipMenu.subscriberOnly
    type: bool
    description: Whether the tip menu is for subscribers only
    value: False
  - name: tipMenu.position
    type: number
    description: Position of the tip menu
    value: 1
  - name: tipMenu.itemCount
    type: number
    description: Number of items
    value: 1
  - name: tipMenu.item#.id
    type: string
    description: Unique identifier of the item at the given index, starting at `0`
  - name: tipMenu.item#.title
    type: string
    description: Title of the item at the given index, starting at `0`
    value: Hydrate
  - name: tipMenu.item#.amount
    type: number
    description: Price in tokens of the item at the given index, starting at `0`
    value: 25
  - name: tipMenu.item#.cooldown
    type: number
    description: Cooldown in seconds of the item at the given index, starting at `0`
    value: 60
  - name: tipMenu.item#.singleUse
    type: bool
    description: Whether the item at the given index can only be used once, starting at `0`
    value: False
  - name: tipMenu.item#.isActive
    type: bool
    description: Whether the item at the given index is enabled, starting at `0`
    value: True
  - name: tipMenu.item#.group
    type: string
    description: Streamer.bot group of the item at the given index, starting at `0`
  - name: tipMenu.item#.counter
    type: number
    description: Streamer.bot counter of the item at the given index, starting at `0`
    value: 12
---
