---
title: Joystick.tv Chat Variables
navigation.title: Joystick.tv Chat
variables:
  - name: messageId
    type: string
    description: Joystick.tv's message identifier
  - name: message
    type: string
    description: Text content of the chat message
    value: Hello!
  - name: messageStripped
    type: string
    description: The chat message with emotes stripped
    value: Hello!
  - name: isInternal
    type: boolean
    description: Was the message sent by a Streamer.bot sub-action or C#?
    value: False
  - name: isBotMessage
    type: boolean
    description: Was the message sent by a bot?
    value: False
  - name: isTest
    type: boolean
    description: Is this event a test?
    value: False
  - name: role
    type: number
    description: The role of the user<br>1=`Viewer`, 2=`VIP`, 3=`Moderator`, 4=`Broadcaster`
    value: 1
  - name: nickname
    type: string
    description: The nickname of the user in chat
  - name: visibility
    type: string
    description: Who can see the message
  - name: highlight
    type: boolean
    description: Is the message highlighted?
    value: False
  - name: isStaff
    type: boolean
    description: Is the user Joystick.tv staff?
    value: False
  - name: isNewUser
    type: boolean
    description: Is the user new to Joystick.tv?
    value: False
  - name: isHost
    type: boolean
    description: Is the user the host of the stream?
    value: False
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
  - name: emoteCount
    type: number
    description: Number of emotes in the chat message
    value: 3
  - name: emotes
    type: List
    description: A C# accessible list of emotes used in the chat message
  - name: badgeCount
    type: number
    description: Number of badges the user has
    value: 1
  - name: badges
    type: List
    description: A C# accessible list of the user's badges
  - name: mentionCount
    type: number
    description: Number of users mentioned in the chat message
    value: 1
  - name: mention#
    type: string
    description: The mentioned user at the given index, starting at `0`
  - name: firstMessage
    type: boolean
    description: Is this the first message **ever** from the user, as seen by Streamer.bot?
    value: False
  - name: firstMessageTimestamp
    type: DateTime
    description: When the user sent their first message
    value: 12/1/2026 8:00:00 PM
  - name: returningChatter
    type: boolean
    description: Has the user chatted before?
    value: True
  - name: rawInput
    type: string
    description: The message received in chat
    value: Hello!
  - name: rawInputEscaped
    type: string
    description: The message escaped
    value: Hello!
  - name: rawInputUrlEncoded
    type: string
    description: The message URL encoded
    value: Hello!
  - name: input.count
    type: number
    description: The number of words in the message received
    value: 1
  - name: input#
    type: string
    description: The `#` word of the message entered, spaces are delimiters and variable names are 0 indexed, so `input0` would give the first word, `input1` would give the second, and so on
  - name: inputEscaped#
    type: string
    description: The indexed word escaped
  - name: inputUrlEncoded#
    type: string
    description: The indexed word URL encoded
---
