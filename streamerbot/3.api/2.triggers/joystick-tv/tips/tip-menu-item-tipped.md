---
title: Tip Menu Item Tipped
description: Trigger for when a Joystick.tv user tips for a tip menu item
version: 1.1.0
parameters:
  - name: Tip Menu Item
    type: Select
    description: Only trigger for this item. Leave empty to trigger for every item
variables:
  - name: tipAmount
    type: number
    description: Number of tokens tipped
    value: 25
  - name: tipMenuItem
    type: string
    description: Title of the tip menu item, empty for a normal tip
    value: Hydrate
  - name: isTipMenuItem
    type: boolean
    description: Is the tip for a tip menu item?
    value: True
  - name: totalTipped
    type: number
    description: Total number of tokens the user has tipped, as seen by Streamer.bot
    value: 250
  - name: tipMenuId
    type: string
    description: Unique identifier of the tip menu
  - name: tipMenuTitle
    type: string
    description: Title of the tip menu
    value: Main Menu
  - name: tipMenuItemId
    type: string
    description: Unique identifier of the item
  - name: tipMenuItemAmount
    type: number
    description: Price of the item in tokens
    value: 25
  - name: tipMenuItemCooldown
    type: number
    description: Cooldown of the item in seconds
    value: 60
  - name: tipMenuItemSingleUse
    type: boolean
    description: Can the item only be used once?
    value: False
  - name: tipMenuItemGroup
    type: string
    description: Streamer.bot group of the item
  - name: counter
    type: number
    description: How often the item has been tipped for
    value: 12
  - name: userCounter
    type: number
    description: How often this user has tipped for the item
    value: 3
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvUser
  - JoystickTvEvent
---

::note
Joystick.tv only sends the title of the item. The variables from `tipMenuId` onwards are only available when Streamer.bot can find that title in your tip menus
::
