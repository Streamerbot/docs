---
title: OBSBOT
description: Integrate Streamer.bot with OBSBOT Center
navigation.icon: null
icon: mdi:webcam
version: 1.1.0
logo: /assets/2.guide/06.integrations/assets/obsbot-logo.png
badge: New
---

Control your [OBSBOT](https://www.obsbot.com){target=\_blank} cameras by connecting Streamer.bot to **OBSBOT Center**

## Configuration

::steps{level=3}

### Enable OSC in OBSBOT Center

Streamer.bot controls OBSBOT Center with OSC. In the settings of OBSBOT Center, turn on OSC and take note of the ports it uses.

### Setup the Connection in Streamer.bot

:::navigate
In Streamer.bot, navigate to **Integrations > OBSBOT**
:::

1. Enable `Auto Connect` to automatically connect to OBSBOT Center when Streamer.bot starts up
2. Enable `Auto Reconnect` to automatically reconnect if the connection is disrupted
3. Check the connection settings below, they have to match the ones in OBSBOT Center
4. Click `Connect`

::::field-group
:::::field{name="OBSBOT Center Host" type=Text default="127.0.0.1"}
The IP address or hostname where OBSBOT Center is running
:::::

:::::field{name="OBSBOT Center Port" type=Number default=16284}
The port number used to communicate with OBSBOT Center
:::::

:::::field{name="Local Port" type=Number default=16285}
The port OBSBOT Center sends its replies to. This has to match the send port in the OSC settings of OBSBOT Center
:::::
::::

:::success
Your cameras are now shown under `Discovered Cameras`!
:::

::

## Usage

:read-more{to="/api/sub-actions/integrations/obsbot"}
:read-more{to="/api/triggers/integrations/obsbot"}
