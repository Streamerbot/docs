---
title: Execute MCP Action
description: Press a key on the MCP Deck of your Elgato Stream Deck
parameters:
  - name: Action
    type: Select
    required: true
    description: Select the action on the MCP Deck to run
variables:
  - name: success
    type: bool
    description: Whether Stream Deck ran the action
    value: True
---

::note
Requires **Stream Deck 8.0** or later with its HTTP server and `Enable MCP Deck` turned on. This can only press keys on the MCP Deck.
:read-more{to="/guide/integrations/elgato-stream-deck#stream-deck-mcp-server"}
::
