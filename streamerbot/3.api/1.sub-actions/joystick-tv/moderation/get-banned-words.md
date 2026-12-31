---
title: Get Banned Words
description: Get the banned words of your Joystick.tv chat
version: 1.1.0
variables:
  - name: getBannedWordsResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
  - name: bannedWordCount
    type: number
    description: Number of banned words
    value: 2
  - name: bannedWords
    type: string
    description: Comma-delimited list of the banned words
    value: spoiler, scam
  - name: bannedWord#
    type: string
    description: The banned word at the given index, starting at `0`
---
