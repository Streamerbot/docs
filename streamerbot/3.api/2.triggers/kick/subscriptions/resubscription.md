---
title: Gift Resubscription
description: Trigger for a Kick Resubscription
variables:
  - name: expiresAt
    type: DateTime
    description: Subcription expiration timestamp (subscribedAt + 1 month)
  - name: duration
    type: number
    description: The duration of subscription
    value: 1
  - name: monthsSubscribed
    type: number
    description: The amount of months subscribed for
    value: 2
  - name: badgeCount
    type: number
    description: Number of badges the user has
    value: 1
  - name: badge
    type: List
    description: The badges the user has, where `#` is the index, starting at `0`. Only the numbered variables below can be read
    children:
      - name: badge.#.id
        type: string
        description: Identifier of the badge
        value: broadcaster
      - name: badge.#.name
        type: string
        description: Name of the badge
        value: Broadcaster
      - name: badge.#.info
        type: string
        description: Additional information about the badge
  - name: color
    type: string
    description: Hex value of the user's chat color
    value: '#e5e5e5'
  - name: colorR
    type: number
    description: The red in RGB of the user's chat color
    value: 229
  - name: colorG
    type: number
    description: The green in RGB of the user's chat color
    value: 229
  - name: colorB
    type: number
    description: The blue in RGB of the user's chat color
    value: 229
commonVariables:
  - KickBroadcaster
  - KickUser
---
