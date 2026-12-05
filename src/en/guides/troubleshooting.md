---
layout: guide.njk
lang: en
translationKey: troubleshooting
order: 8
title: Troubleshooting, error codes, and playing with friends
shortTitle: Troubleshooting
description: Official fixes for load problems, error codes, Easy Anti-Cheat, crashes, and joining a friend on another server.
permalink: /en/guides/troubleshooting/
---

Source check: December 4, 2026 (verified as of December 4, 2026, US Eastern). If these steps do not help, Kefir asks you to contact support. The Help Center lists **robrun.support@kefircyprus.com** and official communities in [How do I contact support and find official communities?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1381-how-do-i-contact-support-and-find-official-communities/).

## The game won’t load, freezes, or crashes

[The game won't load or keeps freezing](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1376-the-game-won-t-load-or-keeps-freezing-what-should-i-do/) says: check your internet connection, restart both the game and Steam, and update your graphics driver. In Steam, go to **Properties → Installed Files → Verify integrity of game files**.

[If the game crashes](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1379-what-should-i-do-if-the-game-crashes/), close unused applications and restart your PC. If crashes persist, send support your PC specs, a description of the crash, and the error message text.

If your **FPS drops sharply when you move the mouse** (the game runs smoothly when you stay still), the Help Center article [What should I do if my FPS drops drastically when moving the mouse?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1383-what-should-i-do-if-my-fps-drops-drastically-when-moving-the-mouse/) says it is caused by an excessively high mouse polling rate and says to lower the "Polling Rate" in your mouse configuration app. The full checklist is on our [voice chat, red screen, and mouse FPS drop page](/en/guides/voice-chat-red-screen-fps-drop/). We are not adding unofficial registry or config advice.

If the **screen turns red**, [the Help Center](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1385-what-should-i-do-if-the-screen-turns-red/) says to open the game’s settings, go to the Graphics tab, and disable HDR; its further steps (reinstall, update graphics drivers, then contact support) are listed on our [voice chat, red screen, and mouse FPS drop page](/en/guides/voice-chat-red-screen-fps-drop/).

If you see **Failed to load il2cpp**, the Help Center says: verify game-file integrity in Steam; reinstall the game; disable your antivirus software; make sure you have the latest Steam client; and make sure you have the latest Windows security updates (check in Windows Update).

If **voice chat** is not working, [the Help Center](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1387-what-should-i-do-if-voice-chat-is-not-working/) says to start by checking that the game has microphone permissions in your PC settings. All eight official steps are on our [voice chat, red screen, and mouse FPS drop page](/en/guides/voice-chat-red-screen-fps-drop/).

## Easy Anti-Cheat

The Steam store page says ROB RUN uses **kernel-level Easy Anti-Cheat**. The Help Center article [What is Easy Anti-Cheat?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1380-what-is-easy-anti-cheat/) says EAC protects the game from cheats, and that using cheats results in a **permanent ban**. If you encounter an EAC error, send support a screenshot and your UID.

On November 23, 2026, Kefir posted [Anti-Cheat Measures and Servers](https://store.steampowered.com/news/app/4262460/view/1849827110441426): more than 200,000 accounts blocked so far, hardware bans being explored, and planned separate servers that require a minimum amount of jail time or a certain total of in-game purchases. The Help Center also has a [ROB RUN Ban Policy](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1384-rob-run-ban-policy/) (ban lengths and appeals). On December 1, 2026, the [ROB RUN: Update](https://store.steampowered.com/news/app/4262460/view/1850460853003599) post launched separate restricted servers: depending on the server, joining requires at least 500 years of jail time or at least $17.99 in total in-game purchases, and TPM 2.0 and Secure Boot must be enabled on your device. All of this is summarized in [Anti-cheat and bans](/en/guides/anti-cheat-bans/).

## Error codes

As of a check on December 4, 2026 (US Eastern), Kefir publishes official error codes in a dedicated Help Center section, [Error Code Guide](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/) (articles 1398–1402). The older article [What should I do if I get an error code?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1377-what-should-i-do-if-i-get-an-error-code/) (#1377) returned HTTP 404 on that check. The full official wording, including long TPM 2.0 and Secure Boot checklists (E-0510–E-0532) that were not in the old table, is on our [official error codes page](/en/guides/error-codes/). If your code is not listed there, copy the text from the error window and send it to support rather than trusting an unofficial table.

The [December 4, 2026 update](https://store.steampowered.com/news/app/4262460/view/1851095567578528) also mentioned “some improvements to connection performance,” an increase to “the minimum image quality setting in the game settings” (no new value published), and “extended prompts upon entering Seasoned servers if the game identifies TPM 2.0 or Secure Boot errors.” See [anti-cheat and bans](/en/guides/anti-cheat-bans/) for the Seasoned / Veterans naming note.

A short list of the codes now documented in that Help Center section:

| Code | What the Help Center says |
| --- | --- |
| E-0101 / E-0110 | The game cannot connect to the server to download configuration or startup data. Usually caused by network disruptions or temporary access restrictions. |
| E-0102 | Data downloaded with errors or was blocked on its way to your PC. Often occurs on guest networks or because of antivirus/firewall interference. |
| E-0124 | An internal game asset loading system error. Verify game-file integrity in Steam. |
| E-0201 | The connection to the game server was lost and was not restored. Check the connection and restart the game. |
| E-0202 | Authentication server is not responding. |
| E-0301 / E-0302 | An outdated version of the game (latest patch not downloaded, or an automatic update postponed). Close the game, restart Steam, and update. |
| E-0303 / E-0304 | Game data was downloaded corrupted or does not match the current version. |
| E-0401 | Failed to authenticate the Steam account (lost connection to authorization servers, or the game was launched in offline mode). |
| E-0403 / E-0404 | Authorization issues (Epic Online Services). |
| E-0405 | Steam is not responding, or an antivirus blocked the game's system library. |
| E-0406 | Steam denied authentication. |
| E-0407 | Steam authentication error. |
| E-0408 | Steam authentication request timed out. |
| E-0501 / E-0502 | Easy Anti-Cheat is not running, corrupted, or blocked by third-party software. |
| E-0503 | Easy Anti-Cheat security violation. |
| E-0510–E-0532 | Easy Anti-Cheat could not verify Secure Boot, the system boot log (Measured Boot), or the TPM. The official step-by-step lists are on the [error codes page](/en/guides/error-codes/). |
| E-0601 | Basic input devices (keyboard and mouse) were not detected. Often occurs via Remote Desktop or cloud streaming. |
| E-0904 | An unexpected internal in-game error. Restart the game; if it persists, copy the error text and send it to support. |

## Joining a friend on another server

[How to invite a friend to a party if it says they are on another server?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1382-how-to-invite-a-friend-to-a-party-if-it-says-they-are-on-another-server/) says: open the **global map**, select the **Prison** location, and click **“Surrender to Feds”**. Once inside, switch to your friend’s server in the prison and resend the party invite.

A [November 20, 2026 patch](https://store.steampowered.com/news/app/4262460/view/1849827110432538) added online friends to the servers list, so you can see which server they are already playing in. In the [November 13 FAQ](https://store.steampowered.com/news/app/4262460/view/1849192144187218), Kefir acknowledged that switching servers is inconvenient (you have to surrender and head back to prison) and said they plan to make server selection simpler.

## System requirements

If the game will not start at all, confirm you meet the [official requirements](/en/guides/what-is-rob-run/#system-requirements).

<div class="sources">

## Sources

- [Troubleshooting and Support](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/140-troubleshooting-and-support/)
- [The game won't load or keeps freezing](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1376-the-game-won-t-load-or-keeps-freezing-what-should-i-do/)
- [Error Code Guide](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/)
- [Update](https://store.steampowered.com/news/app/4262460/view/1851095567578528) (December 4, 2026)
- [What should I do if the game crashes?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1379-what-should-i-do-if-the-game-crashes/)
- [What is Easy Anti-Cheat?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1380-what-is-easy-anti-cheat/)
- [ROB RUN Ban Policy](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1384-rob-run-ban-policy/)
- [Error: Failed to load il2cpp](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1386-error-failed-to-load-il2cpp/)
- [How to invite a friend…](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1382-how-to-invite-a-friend-to-a-party-if-it-says-they-are-on-another-server/)
- [How do I contact support and find official communities?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1381-how-do-i-contact-support-and-find-official-communities/)
- [ROB RUN on Steam](https://store.steampowered.com/app/4262460/ROB_RUN/)
- [Patch notes, November 20, 2026](https://store.steampowered.com/news/app/4262460/view/1849827110432538)
- [Anti-Cheat Measures and Servers](https://store.steampowered.com/news/app/4262460/view/1849827110441426) (November 23, 2026)
- [Answering Your Most Frequently Asked Questions](https://store.steampowered.com/news/app/4262460/view/1849192144187218)

</div>
