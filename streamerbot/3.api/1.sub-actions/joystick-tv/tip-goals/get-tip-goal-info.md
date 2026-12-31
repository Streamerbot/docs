---
title: Get Tip Goal Info
description: Get information about a Joystick.tv tip goal
version: 1.1.0
parameters:
  - name: Tip Goal
    type: Select
    required: true
    description: Title or id of the tip goal. Supports `%variables%`
variables:
  - name: getTipGoalInfoResult
    type: bool
    description: Whether the tip goal was found
    value: True
  - name: tipGoal.id
    type: string
    description: Unique identifier of the tip goal
  - name: tipGoal.title
    type: string
    description: Title of the tip goal
    value: New microphone
  - name: tipGoal.isActive
    type: bool
    description: Whether the tip goal is enabled
    value: True
  - name: tipGoal.amount
    type: number
    description: Tokens needed to reach the goal
    value: 1000
  - name: tipGoal.current
    type: number
    description: Tokens tipped towards the goal, from the last [Tip Goal Increased](/api/triggers/joystick-tv/tip-goals/tip-goal-increased) event
    value: 250
  - name: tipGoal.milestoneCount
    type: number
    description: Number of milestones
    value: 1
  - name: tipGoal.milestone#.id
    type: string
    description: Unique identifier of the milestone at the given index, starting at `0`
  - name: tipGoal.milestone#.title
    type: string
    description: Title of the milestone at the given index, starting at `0`
    value: Halfway there
  - name: tipGoal.milestone#.amount
    type: number
    description: Tokens needed to reach the milestone at the given index, starting at `0`
    value: 500
  - name: tipGoal.milestone#.isActive
    type: bool
    description: Whether the milestone at the given index is enabled, starting at `0`
    value: True
---
