# RuneLite plugin

This section documents the RuneLite plugin: installation, configuration options, and how the plugin maps to Home Assistant services and events.

The plugin source is on [GitHub](https://github.com/db1996/homeassistant).

## Installation

1. Install the plugin from the RuneLite Plugin Hub.
2. Create a Long-Lived Access Token in Home Assistant (Profile → Long-Lived Access Tokens).
3. Open the plugin's settings in RuneLite and set:
   - **Home Assistant Base URL** (e.g. `http://homeassistant.local:8123`)
   - **Home Assistant token** (long-lived access token)
4. Enable the events / entities you want the plugin to send (see the plugin Options page).

## Plugin Options

See the [Options](/runelite-plugin/options) page for all available plugin settings

## Events & Services

The plugin emits events and batches entity updates which the integration consumes. It also syncs your account progress: quests, achievement diaries, combat achievements and the collection log.

See [What the plugin sends](/runelite-plugin/synced-data) for what is sent and when, and the [integration](/integration/index) docs for how to use these events and entities.
