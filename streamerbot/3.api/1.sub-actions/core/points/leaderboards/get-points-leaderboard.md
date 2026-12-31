---
title: Get Points Leaderboard
description: Fetch the points leaderboard for a specific point definition
version: 1.1.0
parameters:
  - name: Point Definition
    type: Select
    required: true
    default: None
    description: Choose the point definition you want to fetch the leaderboard for
  - name: Count
    type: number
    required: true
    default: None
    description: The number of top users to fetch
  - name: Offset
    type: number
    required: true
    default: 0
    description: The starting point for fetching the leaderboard (0-indexed, supports variables)
variables:
  - name: success
    type: bool
    description: Was the leaderboard retrieved?
    value: True
  - name: error
    type: string
    description: Reason for the failure. Only set when the point definition does not exist
    value: Point definition does not exist
  - name: leaderboard.count
    type: number
    description: Number of users returned
    value: 10
  - name: leaderboard.#.userId
    type: string
    description: Unique identifier of the user at this position. `#` starts at `1` and counts the returned users
    value: 12345678
  - name: leaderboard.#.platform
    type: string
    description: Platform of the user
    value: twitch
  - name: leaderboard.#.user
    type: string
    description: Display name of the user. Not set if Streamer.bot does not know the user
    value: Streamerbot
  - name: leaderboard.#.userLogin
    type: string
    description: Login name of the user. Not set if Streamer.bot does not know the user
    value: streamerbot
  - name: leaderboard.#.points
    type: number
    description: Points of the user
    value: 1500
  - name: leaderboard.#.rank
    type: number
    description: Rank of the user in the whole leaderboard, which differs from `#` when you use an `Offset`
    value: 1
  - name: leaderboard.#.lastUpdated
    type: DateTime
    description: When the points of the user last changed
    value: 12/1/2026 8:00:00 PM
  - name: points.id
    type: string
    description: Unique identifier of the point definition
    value: 3f0c8a52-6d1b-4c57-9c0e-2b7f1f3c9a10
  - name: points.name
    type: string
    description: Name of the point definition
    value: Point
  - name: points.pluralname
    type: string
    description: Plural name of the point definition
    value: Points
  - name: points.description
    type: string
    description: Description of the point definition
    value: Generic points for all users
csharpMethods:
  - GetLeaderboard
---