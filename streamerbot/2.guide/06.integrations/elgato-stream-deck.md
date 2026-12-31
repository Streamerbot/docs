---
title: Elgato Stream Deck
description: Integrate Streamer.bot with Elgato Stream Deck
navigation.icon: null
version: 0.2.1
logo: /img/icons/elgato.png
---

::card{icon=i-mdi-bookmark to="https://streamdeck.streamer.bot" target=_blank rel=noopener title="Stream Deck Plugin Documentation"}
Official Elgato Stream Deck Plugin for Streamer.bot
<br>
<small>[streamdeck.streamer.bot](https://streamdeck.streamer.bot)</small>
::

## Stream Deck MCP Server

Starting with Streamer.bot `1.1.0`, you can also control the Stream Deck software itself. This lets you switch profiles, change the title, icon or state of your keys, set the brightness, and get information about your devices, without the plugin.

::warning
This requires **Stream Deck 8.0** or later
::

::steps{level=3}

### Enable the HTTP server in Stream Deck

:::navigate
In Stream Deck, navigate to **Preferences > AI > Server**
:::

Turn on the HTTP server and take note of its port.

To use the [Execute MCP Action](/api/sub-actions/elgato/stream-deck/execute-mcp-action) sub-action, also turn on `Enable MCP Deck`. It can only press keys on the MCP Deck.

### Setup the Connection in Streamer.bot

:::navigate
In Streamer.bot, navigate to **Integrations > Elgato Stream Deck**
:::

1. Under `Stream Deck MCP Server`, enter the same `Port`. The default is `29001`
2. Enable `Auto Connect` and `Auto Reconnect` to stay connected
3. Click `Connect`

::

::note
Changes to a key only work while its page is shown on the device. Titles and icons are saved to your Stream Deck profile
::

:read-more{to="/api/sub-actions/elgato/stream-deck"}
