---
title: Get Reward Info
description: Get the info from a Kick channel reward
parameters:
  - name: Reward
    type: Select
    required: true
    description: Select the channel reward
variables:
  - name: reward.id
    type: string
    description: The unique identifier for the reward
  - name: reward.title
    type: string
    description: The name of the reward
    value: My Reward
  - name: reward.cost
    type: number
    description: The cost of the reward
    value: 200
  - name: reward.description
    type: string
    description: The description of the reward
    value: My Reward description
  - name: reward.backgroundColor
    type: string
    description: The background color of the reward, in hex format
    value: '#00e701'
  - name: reward.enabled
    type: boolean
    description: Is the reward enabled?
    value: True
  - name: reward.paused
    type: boolean
    description: Is the reward paused?
    value: False
  - name: reward.userInputRequired
    type: boolean
    description: Does the viewer have to enter a text?
    value: False
  - name: reward.skipsRequestQueue
    type: boolean
    description: Is the reward completed as soon as it is redeemed?
    value: False
---
