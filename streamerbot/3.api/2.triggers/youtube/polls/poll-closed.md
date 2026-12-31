---
title: Poll Closed
description: Trigger that occurs when a poll is closed
variables:
  - name: poll.question
    type: string
    description: The question asked
  - name: poll.totalVotes
    type: int
    description: The total number of votes cast
  - name: poll.options.count
    type: int
    description: The number of available options
  - name: poll.option#.text
    type: string
    description: The text of the poll option at the given index, starting at `0`
  - name: poll.option#.votes
    type: int
    description: The number of votes cast for this option
  - name: poll.winningOption.text
    type: string
    description: The option that received the most votes OR if there is a tie, the first listed option that tied
  - name: poll.winningOption.votes
    type: int
    description: The number of votes cast for the winning option
  - name: publishedAt
    type: DateTime
    description: When the poll was posted
    value: 8/4/2023 10:56:06 AM
commonVariables:
  - YouTubeUser
  - YouTubeBroadcast
  - YouTubeBroadcaster
---

::note
  A poll has two to four options, so the variables are `poll.option0.text`, `poll.option0.votes`, `poll.option1.text`, `poll.option1.votes` and so on.
::
