---
title: Twitch Message Fragment Variables
navigation.title: Twitch Message Fragments
icon: mdi:twitch
variables:
  - name: parts.count
    type: number
    description: Number of parts in the message
    value: 3
  - name: parts.#.text
    type: string
    description: Text of the message part at the given index, starting at `0`. A message is split into parts, such as text, emotes and mentions
    value: Hello
  - name: parts.#.type
    type: string
    description: Type of the message part
    value: text
  - name: parts.#.textEscaped
    type: string
    description: Text of the message part, escaped
  - name: parts.#.textUrlEncoded
    type: string
    description: Text of the message part, URL encoded
  - name: parts.#.userId
    type: string
    description: Unique identifier of the mentioned user. Only for mentions
    value: 12345678
  - name: parts.#.userLogin
    type: string
    description: Login name of the mentioned user. Only for mentions
    value: streamerbot
  - name: parts.#.userName
    type: string
    description: Display name of the mentioned user. Only for mentions
    value: Streamerbot
  - name: parts.#.<name>
    type: any
    description: Parts that are an emote, cheermote or GIF also have the variables listed for these below, such as `parts.#.imageUrl`
  - name: emotes.count
    type: number
    description: Number of emotes in the message
    value: 1
  - name: emotes.#.text
    type: string
    description: Text of the emote at the given index, starting at `0`
    value: Kappa
  - name: emotes.#.textEscaped
    type: string
    description: Text of the emote, escaped
  - name: emotes.#.textUrlEncoded
    type: string
    description: Text of the emote, URL encoded
  - name: emotes.#.type
    type: string
    description: Type of the emote
  - name: emotes.#.imageUrl
    type: string
    description: URL of the emote image
    value: https://static-cdn.jtvnw.net/emoticons/v2/25/default/dark/2.0
  - name: emotes.#.imageUrlEncoded
    type: string
    description: URL of the emote image, URL encoded
  - name: emotes.#.id
    type: string
    description: Unique identifier of the emote. Only for Twitch emotes
    value: 25
  - name: emotes.#.emoteSetId
    type: string
    description: Unique identifier of the emote set. Only for Twitch emotes
  - name: emotes.#.ownerId
    type: string
    description: Unique identifier of the broadcaster who owns the emote. Only for Twitch emotes
  - name: emotes.#.format
    type: List<string>
    description: Formats the emote is available in. Only for Twitch emotes
  - name: emotes.#.source
    type: string
    description: Service the emote is from. Only for third-party emotes
  - name: emotes.#.zeroWidth
    type: bool
    description: Is it a zero-width emote? Only for third-party emotes
    value: False
  - name: cheers.count
    type: number
    description: Number of cheermotes in the message
    value: 1
  - name: cheers.#.text
    type: string
    description: Text of the cheermote at the given index, starting at `0`
    value: Cheer100
  - name: cheers.#.textEscaped
    type: string
    description: Text of the cheermote, escaped
  - name: cheers.#.textUrlEncoded
    type: string
    description: Text of the cheermote, URL encoded
  - name: cheers.#.bits
    type: number
    description: Number of Bits of the cheermote
    value: 100
  - name: cheers.#.tier
    type: number
    description: Tier of the cheermote
    value: 100
  - name: cheers.#.color
    type: string
    description: Color of the cheermote
  - name: cheers.#.prefix
    type: string
    description: Prefix of the cheermote
    value: Cheer
  - name: cheers.#.imageUrl
    type: string
    description: URL of the cheermote image
  - name: cheers.#.imageUrlEncoded
    type: string
    description: URL of the cheermote image, URL encoded
  - name: gifs.count
    type: number
    description: Number of GIFs in the message
    value: 1
  - name: gifs.#.text
    type: string
    description: Text of the GIF at the given index, starting at `0`
  - name: gifs.#.gifId
    type: string
    description: Unique identifier of the GIF
  - name: gifs.#.imageUrl
    type: string
    description: URL of the GIF
  - name: gifs.#.imageUrlEncoded
    type: string
    description: URL of the GIF, URL encoded
---
