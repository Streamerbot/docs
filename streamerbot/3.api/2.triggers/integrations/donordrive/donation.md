---
title: Donation
description: Trigger for a DonorDrive Donation
version: 0.1.5
variables:
  - name: donorName
    type: string
    description: The name of the donor
  - name: donorAvatarUrl
    type: string
    description: The URL of the donor's avatar
  - name: donorIsAnonymous
    type: boolean
    description: Is the donor anonymous?
    value: True
  - name: created
    type: DateTime
    description: When the donation was made, in UTC. Older versions than `1.1.0` did not use true UTC
    value: 12/1/2026 8:00:00 PM
  - name: recipientName
    type: string
    description: The broadcaster's name used in the DonorDrive
  - name: donorMessage
    type: string
    description: The message of the donor
  - name: donorAmount
    type: number
    description: The amount that the donor has given
    value: 10
  - name: isTeam
    type: boolean
    description: Is this a team?
    value: True
  - name: isParticipant
    type: boolean
    description: Is the user a participant?
    value: True
  - name: profileName
    type: string
    description: The name of the profile
  - name: profileTeamName
    type: string
    description: The name of the profile's team
  - name: profileTeamParticipants
    type: number
    description: Number of participants in the team. Only set when `isTeam` is `True`
    value: 12
  - name: eventName
    type: string
    description: The name of the event
  - name: goal
    type: number
    description: The total goal
    value: 200
  - name: donations
    type: array
    description: An array of the donations
  - name: raised
    type: number
    description: The total amount of money that has been raised
    value: 100
  - name: donorAmountHidden
    type: boolean
    description: Did the donor hide the amount? `donorAmount` is `0` when hidden
    value: False
  - name: isRegFee
    type: boolean
    description: Is this donation a registration fee?
    value: False
---

:wip

## Parameters
::field-group
  ::field{name=DonorDrive type=Select required}
    Choose a configured DonorDrive Provider
    - Select `Any` to trigger on any provider
  ::
::