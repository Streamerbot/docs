---
title: Poll Started
description: Trigger for when a poll is started
variables:
  - name: publishedAt
    type: DateTime
    description: When the poll was posted
    value: 8/4/2023 10:56:06 AM
  - name: poll.question
    type: string
    description: The question asked
  - name: poll.totalVotes
    type: number
    description: The total number of votes cast
  - name: poll.options.count
    type: number
    description: The number of available options
    value: 2
  - name: poll.option#.text
    type: string
    description: The text of the poll option at the given index, starting at `0`
  - name: poll.option#.votes
    type: number
    description: The number of votes cast for this option
commonVariables:
  - YouTubeUser
  - YouTubeBroadcast
  - YouTubeBroadcaster
---
