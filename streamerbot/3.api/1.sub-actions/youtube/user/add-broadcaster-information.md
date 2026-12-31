---
title: Add Broadcaster Information
description: Add information about your YouTube account and monitored broadcasts
variables:
  - name: broadcastUserName
    type: string
    description: The name of the broadcaster
  - name: broadcastUserId
    type: string
    description: The channel ID of the broadcaster
  - name: broadcastUserProfileImage
    type: string
    description: URL of the profile image of the broadcaster
  - name: broadcastUserType
    type: string
    description: The platform of the broadcaster
    value: youtube
  - name: broadcasts.monitored.count
    type: number
    description: The number of monitored broadcasts
    value: 1
  - name: broadcasts.monitored.#.id
    type: string
    description: The ID of the broadcast at the given index, starting at `0`
  - name: broadcasts.monitored.#.title
    type: string
    description: The title of the broadcast
  - name: broadcasts.monitored.#.description
    type: string
    description: The description of the broadcast
  - name: broadcasts.monitored.#.status
    type: string
    description: The status of the broadcast
  - name: broadcasts.monitored.#.categoryName
    type: string
    description: The name of the category of the broadcast
  - name: broadcasts.monitored.#.tags
    type: string
    description: The tags of the broadcast, separated by commas
---
