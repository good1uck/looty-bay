---
layout: guide.njk
lang: en
translationKey: error-codes
order: 22
title: "Official error codes: network, files, Steam login, and Easy Anti-Cheat"
shortTitle: Official error codes
description: The full official ROB RUN Error Code Guide from Kefir’s Help Center — network, game files, account login, Easy Anti-Cheat TPM and Secure Boot errors, and the official steps for each code.
permalink: /en/guides/error-codes/
---

This page transcribes Kefir’s Help Center [Error Code Guide](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/) section, published as articles [Network and data](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1398-network-and-data/) (#1398), [Game version and files](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1399-game-version-and-files/) (#1399), [Account and authorization](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1400-account-and-authorization/) (#1400), [Anti-Cheat](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1401-anti-cheat/) (#1401), and [Other](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1402-other/) (#1402). Source check: December 4, 2026 (verified as of December 4, 2026, US Eastern). This is an unofficial fan site. We add no unofficial registry, BIOS, or “FPS boost” advice; if a step is not in those articles, it is not here. If an official article changes, trust the official article.

The older Help Center article “What should I do if I get an error code?” (#1377), which this site previously cited, returned HTTP 404 on this check. The codes that used to be in that article now appear in the new section, and article #1401 adds a longer list of Easy Anti-Cheat, TPM 2.0, and Secure Boot codes that were not in the old table.

The [December 4, 2026 Steam update](https://store.steampowered.com/news/app/4262460/view/1851095567578528) also “added extended prompts upon entering Seasoned servers if the game identifies TPM 2.0 or Secure Boot errors.” That post uses the name **Seasoned servers**. The Help Center article [Which Server should you choose and how to get access?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1396-which-server-should-you-choose-and-how-to-get-access/) still lists **First-timers**, **Veterans**, and **Repeat Offenders**. Kefir has not said whether “Seasoned” is another name for one of those options, so we do not treat the names as the same. Official steps for TPM and Secure Boot errors are in article #1401, quoted below.

For loading problems, crashes, voice chat, a red screen, and joining a friend, see the main [troubleshooting guide](/en/guides/troubleshooting/). For bans and restricted servers, see [anti-cheat and bans](/en/guides/anti-cheat-bans/). If your code is not listed here, the Help Center says to copy the text from the error window and send it to support.

## Network and data

From [Network and data](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1398-network-and-data/):

**E-0101 / E-0110** — The game cannot connect to the server to download configuration or startup data. This usually happens due to network disruptions or temporary access restrictions.

- Solution: Check your internet connection and make sure websites load correctly.

**E-0102** — Data downloaded with errors or was blocked on its way to your PC. This often occurs when connected to guest networks (hotels, cafes, public Wi-Fi) or due to interference from your antivirus/firewall.

- Solution: Switch to a home network without an authorization page, disable the proxy, or temporarily pause HTTPS scanning in your antivirus settings.

**E-0124** — An internal game asset loading system error.

- Solution: Verify the integrity of game files via Properties in Steam.

**E-0201** — The game was already running, but the connection to the game server was lost and was not restored.

- Solution: Check your connection and restart the game.

**E-0202** — Authentication server is not responding.

- Solution: Check whether other websites load and ensure your internet provider isn't blocking the connection. If the error persists, copy the text from the error window and send it to support.

## Game version and files

From [Game version and files](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1399-game-version-and-files/):

**E-0301 / E-0302** — An outdated version of the game. This happens if you haven't downloaded the latest patch, or if an automatic update has been postponed.

- Solution: Close the game, restart Steam, and update the game.

**E-0303 / E-0304** — Game data was downloaded corrupted or does not match the current game version.

- Solution: Wait 10–15 minutes, disable the proxy, verify the integrity of game files via Properties in Steam, and update the game.

## Account and authorization

From [Account and authorization](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1400-account-and-authorization/):

**E-0401** — Failed to authenticate the Steam account. This typically happens if the client has lost its connection to the authorization servers, or if the game was launched in offline mode.

- Solution: Make sure Steam is running in online mode and that you are logged into the correct account. Restart Steam and the game.

**E-0403 / E-0404** — Authorization issues (Epic Online Services).

- Solution: Verify the integrity of files via Steam, add the game to your antivirus exceptions, and restart your PC.

**E-0405** — Steam is not responding, or an antivirus blocked the game's system library.

- Solution: Check your antivirus quarantine, launch Steam, and verify the integrity of game files. Launch the game directly from your Steam library.

**E-0406** — Steam denied authentication.

- Solution: Make sure Steam is running, online (not in Offline Mode), and logged into the correct account. Then restart Steam and the game.

**E-0407** — Steam authentication error.

- Solution: Restart Steam and the game, check your network connection, and try switching your connection type. If the error persists, copy the text from the error window and send it to support.

**E-0408** — Steam authentication request timed out.

- Solution: Make sure Steam is on, check the status of Steam services, and restart Steam and the game.

## Anti-Cheat, TPM 2.0, and Secure Boot

From [Anti-Cheat](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1401-anti-cheat/). Several of these solutions include official BIOS, BitLocker, and TPM steps. Follow the official article if anything is unclear, and back up your data where the article says to. This page is not a substitute for your motherboard manual or for Microsoft’s documentation.

**E-0501 / E-0502** — Easy Anti-Cheat is not running, is corrupted, or is blocked by third-party software. In this case, there are several steps that you could try:

- Solution: Launch the game exclusively through Steam, stop your antivirus, verify file integrity via Properties in Steam, and restart your PC.

**E-0503** — Easy Anti-Cheat security violation.

- Solution: Verify the integrity of the game files and relaunch the game. Also, check your internet connection. Try switching from Wi-Fi to a wired (Ethernet) connection or vice versa. This will help rule out issues with a specific connection type.

**E-0510** — Easy Anti-Cheat failed to verify the system boot process.

- Solution: Try the steps for E-0511, then for E-0512. If the error persists, copy the text from the error window and send it to support.

**E-0511** — Easy Anti-Cheat could not verify that Secure Boot is enabled.

1. Check the current status: Press Win+R and enter `msinfo32`. The "BIOS Mode" entry should be "UEFI," and the "Secure Boot State" entry should be "On."
2. If "BIOS Mode" is set to "Legacy," the system disk must be in the GPT format. To verify, go to "Disk Management," right-click the disk, select "Properties," then "Volumes," and check the "Partition style." If it is MBR, you must convert the disk using the Microsoft `mbr2gpt` utility (ensure you back up your data first).
3. In your BIOS/UEFI settings, disable CSM (Compatibility Support Module) and enable UEFI boot mode.
4. Enable Secure Boot and set the keys to their defaults—look for options such as "Standard," "Install Default Secure Boot Keys," or something similar.
5. Save your settings, boot into Windows, and check `msinfo32` again. The specific names of BIOS settings vary by motherboard manufacturer; consult your motherboard's manual for precise instructions.

**E-0512** — Easy Anti-Cheat was unable to verify the system boot log (Measured Boot).

1. Restart your PC via Start → "Restart" (do not use "Shut down"); when "Fast Startup" is enabled, Windows does not regenerate the log.
2. Disable "Fast Startup": Control Panel → Power Options → Choose what the power buttons do → "Change settings that are currently unavailable" → uncheck "Turn on fast startup".
3. Disable hibernation: open Command Prompt as an administrator and run `powercfg /h off`.
4. Ensure that the `C:\Windows\Logs\MeasuredBoot` folder is not empty, and configure any cleaning software (such as CCleaner) to exclude this folder from deletion.
5. If you encounter the message "Quote not found": check the status of the TPM (press Win+R, type `tpm.msc` — it should state "The TPM is ready for use") and update your BIOS.
6. Always restart your PC after updating the BIOS or any drivers.

**E-0513** — Secure Boot is enabled, but one of the boot components is signed with a non-standard key.

1. In the BIOS/UEFI, reset the Secure Boot keys to their factory defaults—look for an option such as "Restore Factory Keys," "Install Default Secure Boot Keys," or something similar.
2. Remove any third-party bootloaders or programs that install their own UEFI drivers. Please note: resetting the keys may prevent a secondary operating system (such as Linux) from booting.
3. If the certificate name contains "Microsoft" (for example, "CN=Microsoft UEFI CA 2023"), copy the text from the error window and send it to support.

**E-0514** — Secure Boot is enabled, but the boot component is authorized manually.

- Solution: Reset Secure Boot keys to factory defaults in the BIOS/UEFI, as for E-0513.

**E-0520** — Easy Anti-Cheat failed to verify the TPM certificate.

- Solution: Try the steps for E-0522. If the issue persists, copy the text from the error window and send it to support.

**E-0521** — The Easy Anti-Cheat was unable to verify the authenticity of the TPM.

1. Update the motherboard BIOS: newer versions include fixes for AMD fTPM and Intel PTT firmware.
2. Do not run the game inside a virtual machine.
3. If that does not help, follow the steps for E-0522.

**E-0522** — TPM verification failed: Failed to verify EK certificate.

1. Update the motherboard BIOS: for AMD fTPM and Intel PTT, this often resolves the issue.
2. Check your internet connection: Windows downloads an EK (Endorsement Key) certificate from the TPM manufacturer.
3. Verify the presence of the certificate: run PowerShell as an administrator and execute `Get-TpmEndorsementKeyInfo`. If the `ManufacturerCertificates` and `AdditionalCertificates` fields are empty, the certificate is missing; check again after updating the BIOS and rebooting while connected to the internet.
4. Do not run the game inside a virtual machine: an emulated TPM does not have a manufacturer certificate.
5. Reinstall EAC: run EasyAntiCheat_EOS_Setup.exe from the game folder and select "Repair."
6. Last resort: clear the TPM (Win+R → tpm.msc → "Clear TPM"). IMPORTANT: before doing this, suspend BitLocker (Control Panel → BitLocker Drive Encryption → "Suspend protection") and ensure that you have the recovery key. Otherwise, you may lose access to the data on the drive. Additionally, your Windows Hello PIN will be reset.

**E-0523** — TPM verification failed: Missing EkCert.

- Solution: Same instructions as for E-0522.

**E-0524** — TPM verification failed: Failed to load player's TPM certificate.

- Solution: Reinstall EAC: run EasyAntiCheat_EOS_Setup.exe from the game folder and select "Repair." If that doesn't help, follow the steps for E-0522.

**E-0530** — Easy Anti-Cheat failed to communicate with the TPM.

- Solution: Try the steps for E-0531. If the issue persists, copy the text from the error window and send it to support.

**E-0531** — TPM verification failed: Unable to communicate with tpm.

1. Check the TPM status: Press Win+R and enter `tpm.msc`. It should state "The TPM is ready for use." If it says that a compatible TPM cannot be found, it is disabled in the BIOS.
2. Enable the TPM in the BIOS/UEFI. The setting may be labeled differently depending on the system—look for terms such as "AMD fTPM," "Intel PTT," "Security Device Support," or "TPM Device."
3. Update the BIOS and chipset drivers from the motherboard manufacturer's website.
4. Check the TPM service: Press Win+R, enter `services.msc`, and ensure that the "TPM Base Services" (TBS) service is running.
5. Restart your PC.

**E-0532** — TPM verification failed: Failed to create TPM challenge.

- Solution: Restart the PC and check the TPM status in tpm.msc. If the error persists, follow the steps for E-0531.

## Other

From [Other](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1402-other/):

**E-0601** — Basic input devices (keyboard and mouse) were not detected. This error often occurs when playing via Remote Desktop or cloud streaming services.

- Solution: Connect a physical keyboard and mouse directly to the PC before launching the game and avoid remote access sessions.

**E-0904** — An unexpected internal in-game error.

- Solution: Restart the game. If the error persists, copy the text from the error window and send it to support.

## If these steps do not help

The articles above repeatedly say: if the error persists, copy the text from the error window and send it to support. Contact details are on our [support and feedback page](/en/guides/support-and-feedback/) and in [How do I contact support and find official communities?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1381-how-do-i-contact-support-and-find-official-communities/) (support email: **robrun.support@kefircyprus.com**).

We do not list unofficial error-code tables, and we do not add BIOS settings or commands that are not in the official articles.

<div class="sources">

## Sources

- [Error Code Guide](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/) (Help Center section)
- [Network and data](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1398-network-and-data/) (#1398)
- [Game version and files](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1399-game-version-and-files/) (#1399)
- [Account and authorization](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1400-account-and-authorization/) (#1400)
- [Anti-Cheat](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1401-anti-cheat/) (#1401)
- [Other](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1402-other/) (#1402)
- [Update](https://store.steampowered.com/news/app/4262460/view/1851095567578528) (December 4, 2026)
- [Which Server should you choose and how to get access?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1396-which-server-should-you-choose-and-how-to-get-access/)

</div>
