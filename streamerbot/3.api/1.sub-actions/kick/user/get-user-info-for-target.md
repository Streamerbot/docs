---
title: Get User Info for Target
description: Fetch Kick user data and populate a set of variables
parameters:
  - name: User Login
    type: Text
    required: true
    description: Enter the login name of a Kick user, or a variable such as `%userName%`
variables:
  - name: targetUser
    description: Display name of the target user
  - name: targetUserName
    description: User name of the target user
  - name: targetUserId
    description: User Id of the target user
  - name: targetDescription
    description: The user's channel description
  - name: targetDescriptionEscaped
    description: The user's channel description but URL encoded
  - name: targetUserProfileImageUrl
    description: link to the profile image of the target user
  - name: targetUserProfileImageEscaped
    description: The url to the user's profile image URL encoded
  - name: targetUserType
    description: The platform of the target user, always `kick`
  - name: targetUserPlatform
    type: string
    description: The platform of the target user
    value: kick
  - name: targetIsSubscribed
    type: boolean
    description: Is the target user subscribed to your channel?
    value: False
  - name: targetIsModerator
    type: boolean
    description: Is the target user a moderator in your channel?
    value: False
  - name: targetChannelTitle
    type: string
    description: The stream title of the target user
  - name: category.id
    type: number
    description: The ID of the category of the target user
    value: 15
  - name: category.name
    type: string
    description: The name of the category of the target user
    value: Just Chatting
  - name: category.thumbnail
    type: string
    description: URL of the thumbnail of the category
  - name: isLive
    type: boolean
    description: Is the target user live?
    value: True
  - name: isMature
    type: boolean
    description: Is the stream marked as mature content?
    value: False
  - name: stream.startTime
    type: DateTime
    description: When the stream started. Only when live
    value: 8/4/2023 10:56:06 AM
  - name: stream.language
    type: string
    description: The language of the stream. Only when live
    value: en
  - name: stream.viewerCount
    type: number
    description: The number of viewers. Only when live
    value: 42
  - name: addTargetResult
    type: boolean
    description: Whether or not a user was found with the value that was used
    value: True
---
