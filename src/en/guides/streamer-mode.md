---
layout: guide.njk
lang: en
translationKey: streamer-mode
order: 20
title: "Streamer Mode and OBS / Streamlabs integration — what the Help Center says"
shortTitle: Streamer Mode
description: What ROB RUN's Streamer Mode hides, where to turn it on, how the OBS Studio and Streamlabs Desktop integration added on December 1, 2026 is set up, and what it does not hide.
permalink: /en/guides/streamer-mode/
---

This page summarizes the Help Center article [What is Streamer Mode?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1389-what-is-streamer-mode/) (Getting Started section) and the [December 1, 2026 update post](https://store.steampowered.com/news/app/4262460/view/1850460853003599) on Steam. Source check: December 1, 2026 (verified as of December 1, 2026, US Eastern). This is an unofficial fan site; if the official article changes, trust the official article.

## What Streamer Mode is for

The Help Center says Streamer Mode (in-game name: **Streamer Mode**) "helps hide information that could allow viewers to identify your server, settlement, or base location." The December 1 update says Kefir "expanded the hiding of settlement data" in Streamer Mode and "added experimental integration with OBS Studio and Streamlabs Desktop," so that "when opening certain screens, the game can now automatically trigger a stream overlay."

## How to turn it on

The article gives the path **Settings → Social → Streamer Mode**.

## What it changes on its own (no OBS or Streamlabs connection)

According to the Help Center, without a connection to broadcasting software Streamer Mode:

- replaces your UID, server identifiers, and settlement names in various windows and notifications with "Hidden";
- removes markers for your home, the homes and locations of group members, and tax collection points from the global map;
- masks information in the property and sales center records opened via the quick access panel;
- opens the global map fully zoomed out and not focused on your base;
- disables radio playback in vehicles for you and hides the button used to turn it on.

### What it does not hide

The article warns that **server names in the selection list remain visible**, and that the **"Copy Server ID"** button in the settings still copies the actual identifier, including the region. Keep the server list and that button off stream yourself.

## OBS Studio or Streamlabs integration (experimental)

The Help Center says the integration lets the game automatically enable a selected source in OBS or Streamlabs when sensitive information needs to be hidden from viewers. Your viewers see that source over the game while you still see the game as usual. If the connection drops or something goes wrong when switching scenes, the game's built-in privacy protection turns on automatically. The December 1 post calls the integration **experimental**.

In **Settings → Social → Streamer Mode**, the article says to:

1. Enable Streamer Mode.
2. In the **Provider** field, select OBS or Streamlabs.
3. Fill in the connection settings: **IP address** (for connecting to the broadcasting software), **Port** (connection port), **Secret** (password or secret connection key), and **Source** (the exact name of the source that should overlay the game image).

To turn the integration off, select **None** in the Provider section.

### Enabling WebSocket in OBS Studio

The article's steps:

1. Open **Service → WebSocket Server Settings** (this is the wording the Help Center uses for the OBS menu).
2. Under "Plugin Settings", enable **Enable WebSocket server**.
3. Click **Show connection details**; the window that opens has the information you need for the game settings.
4. You can use any source for the blur effect and set it up however you like. The article mentions the OBS Composite Blur plugin as one option.
5. Fill in the details in your game settings.

### Enabling third-party connections in Streamlabs

1. Open the settings window with the gear icon in the top-right corner.
2. Go to **Mobile → Third Party Connections** and enable **Allow third party connections**.
3. Fill in the details in the game settings. The article says the **API Token** is the secret key used for the connection.

## Not officially stated

The official text does not list exactly which screens trigger the overlay, does not publish default port numbers, and does not say whether other broadcasting programs are supported. We do not guess these. If the integration misbehaves, the [support and feedback guide](/en/guides/support-and-feedback/) explains how to contact Kefir. Other changes from the same update are in the [patch log](/en/guides/updates-and-patch-log/), and settlement basics are in the [settlement ownership guide](/en/guides/settlement-ownership/).

<div class="sources">

## Sources

- [Help Center: What is Streamer Mode?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1389-what-is-streamer-mode/)
- [ROB RUN: Update](https://store.steampowered.com/news/app/4262460/view/1850460853003599) (December 1, 2026)

</div>
