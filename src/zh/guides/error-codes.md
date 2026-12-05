---
layout: guide.njk
lang: zh
translationKey: error-codes
order: 22
title: "官方错误代码：网络、文件、Steam 登录与 Easy Anti-Cheat"
shortTitle: 官方错误代码
description: 逐条转述 Kefir 帮助中心《ROB RUN》错误代码指南（Error Code Guide）：网络、游戏文件、账户登录，以及 Easy Anti-Cheat 的 TPM 与安全启动（Secure Boot）错误和官方处理步骤。
permalink: /zh/guides/error-codes/
---

本页转述 Kefir 帮助中心的[错误代码指南（Error Code Guide）](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/)栏目，对应文章为 [Network and data](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1398-network-and-data/)（网络与数据，#1398）、[Game version and files](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1399-game-version-and-files/)（游戏版本与文件，#1399）、[Account and authorization](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1400-account-and-authorization/)（账户与认证，#1400）、[Anti-Cheat](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1401-anti-cheat/)（反作弊，#1401）和 [Other](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1402-other/)（其他，#1402）。来源核对日期：2026 年 12 月 4 日（verified as of December 4, 2026，美国东部时间）。本站为非官方粉丝站点。我们不补充官方文章里没有的注册表、BIOS 或“提帧”做法；官方文章没写的步骤，这里也不会写。如果官方文章有改动，以官方文章为准。

本站此前引用的帮助中心旧文 “What should I do if I get an error code?”（出现错误代码该怎么办？，#1377）在本次核对时返回 HTTP 404。旧文里的代码现已出现在上述新栏目中；#1401 还新增了一组旧表里没有的 Easy Anti-Cheat、TPM 2.0 和安全启动（Secure Boot）代码。

[2026 年 12 月 4 日的 Steam 更新](https://store.steampowered.com/news/app/4262460/view/1851095567578528)还写明：进入 **Seasoned servers** 时，如果游戏检测到 TPM 2.0 或安全启动错误，会显示更详细的提示（extended prompts）。该公告使用的名称是 **Seasoned servers**。帮助中心文章 [Which Server should you choose and how to get access?（该选哪个服务器、如何获得进入资格？）](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1396-which-server-should-you-choose-and-how-to-get-access/) 目前列出的仍是 **First-timers**（新手服）、**Veterans**（老手服）和 **Repeat Offenders**（惯犯服）。Kefir 没有说明 “Seasoned” 是不是其中某一项的别称，因此我们不把这两个名称当成一回事。TPM 和安全启动错误的官方步骤见下文转述的 #1401。

加载失败、崩溃、语音、红屏，以及与好友会合，见[故障排除指南](/zh/guides/troubleshooting/)。封禁与限制服务器见[反作弊与封禁](/zh/guides/anti-cheat-bans/)。如果你的代码不在本页，帮助中心的说法是：复制错误窗口里的文字，发给支持。

## 网络与数据（Network and data）

摘自 [Network and data](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1398-network-and-data/)：

**E-0101 / E-0110** — 游戏无法连接到服务器以下载配置或启动数据。这通常由网络中断或临时访问限制引起。

- 解决办法：检查网络连接，并确认其他网站能正常打开。

**E-0102** — 数据下载出错，或在到达电脑途中被拦截。常见于酒店、咖啡馆、公共 Wi-Fi 等访客网络，或杀毒 / 防火墙干扰。

- 解决办法：改用没有认证页面的家庭网络，关闭代理（proxy），或暂时暂停杀毒软件的 HTTPS 扫描。

**E-0124** — 游戏资源加载系统内部错误。

- 解决办法：在 Steam 的 Properties（属性）中验证游戏文件完整性。

**E-0201** — 游戏已在运行，但与游戏服务器的连接中断且未能恢复。

- 解决办法：检查连接并重启游戏。

**E-0202** — 认证服务器没有响应。

- 解决办法：确认其他网站能打开，并检查网络服务商是否在拦截连接。若仍然出错，复制错误窗口里的文字发给支持。

## 游戏版本与文件（Game version and files）

摘自 [Game version and files](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1399-game-version-and-files/)：

**E-0301 / E-0302** — 游戏版本过旧。通常是因为还没有下载最新补丁，或自动更新被推迟。

- 解决办法：关闭游戏，重启 Steam，并更新游戏。

**E-0303 / E-0304** — 游戏数据下载损坏，或与当前版本不匹配。

- 解决办法：等待 10 到 15 分钟，关闭代理，在 Steam 的 Properties 中验证游戏文件完整性，并更新游戏。

## 账户与认证（Account and authorization）

摘自 [Account and authorization](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1400-account-and-authorization/)：

**E-0401** — Steam 账户认证失败。常见原因是客户端与认证服务器的连接中断，或游戏是在离线模式（offline mode）下启动的。

- 解决办法：确认 Steam 处于在线模式，且登录的是正确账户。然后重启 Steam 和游戏。

**E-0403 / E-0404** — 认证问题（Epic Online Services）。

- 解决办法：在 Steam 中验证文件完整性，把游戏加入杀毒软件白名单，并重启电脑。

**E-0405** — Steam 没有响应，或杀毒软件拦截了游戏的系统库。

- 解决办法：检查杀毒隔离区，启动 Steam，并验证游戏文件完整性。从 Steam 库直接启动游戏。

**E-0406** — Steam 拒绝认证。

- 解决办法：确认 Steam 已启动、处于在线状态（不是离线模式 Offline Mode），且登录了正确账户。然后重启 Steam 和游戏。

**E-0407** — Steam 认证错误。

- 解决办法：重启 Steam 和游戏，检查网络，并尝试更换连接方式。若仍然出错，复制错误窗口里的文字发给支持。

**E-0408** — Steam 认证请求超时。

- 解决办法：确认 Steam 已打开，查看 Steam 服务状态，然后重启 Steam 和游戏。

## 反作弊、TPM 2.0 与安全启动（Anti-Cheat）

摘自 [Anti-Cheat](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1401-anti-cheat/)。其中若干解决办法包含官方给出的 BIOS、BitLocker 和 TPM 步骤。如有不清楚的地方，请以官方文章为准，并在文章要求备份的地方先备份数据。本页不能替代主板说明书或 Microsoft 文档。

**E-0501 / E-0502** — Easy Anti-Cheat 未运行、已损坏，或被第三方软件拦截。可以尝试以下步骤：

- 解决办法：只通过 Steam 启动游戏，停止杀毒软件，在 Steam 的 Properties 中验证文件完整性，并重启电脑。

**E-0503** — Easy Anti-Cheat 安全违规。

- 解决办法：验证游戏文件完整性并重新启动游戏。同时检查网络。可尝试在 Wi-Fi 和有线（Ethernet）之间切换，以排除某一种连接方式的问题。

**E-0510** — Easy Anti-Cheat 未能验证系统启动过程。

- 解决办法：先按 E-0511 的步骤操作，再按 E-0512。若仍然出错，复制错误窗口里的文字发给支持。

**E-0511** — Easy Anti-Cheat 无法确认安全启动（Secure Boot）已开启。

1. 检查当前状态：按 Win+R，输入 `msinfo32`。“BIOS Mode” 一项应为 “UEFI”，“Secure Boot State” 一项应为 “On”。
2. 如果 “BIOS Mode” 是 “Legacy”，系统盘必须是 GPT 格式。验证方法：打开“磁盘管理”（Disk Management），右键点击磁盘，选择“属性”（Properties），再打开 “Volumes”，查看 “Partition style”。如果是 MBR，必须用 Microsoft 的 `mbr2gpt` 工具转换（转换前请先备份数据）。
3. 在 BIOS/UEFI 设置中，关闭 CSM（Compatibility Support Module），并启用 UEFI 启动模式。
4. 开启安全启动，并把密钥恢复为默认值——寻找类似 “Standard”、“Install Default Secure Boot Keys” 的选项。
5. 保存设置，进入 Windows，再次查看 `msinfo32`。BIOS 选项的具体名称因主板厂商而异；精确操作请查阅主板说明书。

**E-0512** — Easy Anti-Cheat 无法验证系统启动日志（Measured Boot）。

1. 通过“开始”菜单选择 “Restart”（重启）来重启电脑（不要用 “Shut down” 关机）；在开启“快速启动”（Fast Startup）时，Windows 不会重新生成该日志。
2. 关闭“快速启动”：控制面板 → 电源选项（Power Options）→ 选择电源按钮的功能 → “更改当前不可用的设置” → 取消勾选 “Turn on fast startup”。
3. 关闭休眠：以管理员身份打开命令提示符，运行 `powercfg /h off`。
4. 确认 `C:\\Windows\\Logs\\MeasuredBoot` 文件夹不是空的，并在清理软件（文章举例为 CCleaner）中把该文件夹排除在删除范围之外。
5. 如果遇到 “Quote not found” 这一提示：检查 TPM 状态（按 Win+R，输入 `tpm.msc`——应显示 “The TPM is ready for use”），并更新 BIOS。
6. 更新 BIOS 或任何驱动程序后，务必重启电脑。

**E-0513** — 安全启动已开启，但某一个启动组件使用了非标准密钥签名。

1. 在 BIOS/UEFI 中，把安全启动密钥重置为出厂默认值——寻找类似 “Restore Factory Keys”、“Install Default Secure Boot Keys” 的选项。
2. 移除会安装自己的 UEFI 驱动的第三方引导程序或软件。请注意：重置密钥可能导致第二个操作系统（例如 Linux）无法启动。
3. 如果证书名称里包含 “Microsoft”（例如 “CN=Microsoft UEFI CA 2023”），复制错误窗口里的文字发给支持。

**E-0514** — 安全启动已开启，但该启动组件是手动授权的。

- 解决办法：在 BIOS/UEFI 中把安全启动密钥重置为出厂默认值，步骤与 E-0513 相同。

**E-0520** — Easy Anti-Cheat 未能验证 TPM 证书。

- 解决办法：先按 E-0522 的步骤操作。若仍然出错，复制错误窗口里的文字发给支持。

**E-0521** — Easy Anti-Cheat 无法验证 TPM 的真实性。

1. 更新主板 BIOS：较新的版本包含针对 AMD fTPM 和 Intel PTT 固件的修复。
2. 不要在虚拟机里运行游戏。
3. 如果仍无帮助，按 E-0522 的步骤操作。

**E-0522** — TPM 验证失败：未能验证 EK 证书（Failed to verify EK certificate）。

1. 更新主板 BIOS：对 AMD fTPM 和 Intel PTT 来说，这常常能解决问题。
2. 检查网络连接：Windows 会从 TPM 制造商下载 EK（Endorsement Key，背书密钥）证书。
3. 确认证书是否存在：以管理员身份运行 PowerShell，执行 `Get-TpmEndorsementKeyInfo`。如果 `ManufacturerCertificates` 和 `AdditionalCertificates` 字段是空的，说明证书缺失；请在更新 BIOS 并在联网状态下重启后再查一次。
4. 不要在虚拟机里运行游戏：模拟的 TPM 没有制造商证书。
5. 重装 EAC：在游戏文件夹中运行 EasyAntiCheat_EOS_Setup.exe，并选择 “Repair”（修复）。
6. 最后手段：清除 TPM（Win+R → tpm.msc → “Clear TPM”）。重要：操作前请先暂停 BitLocker（控制面板 → BitLocker Drive Encryption → “Suspend protection”），并确认你持有恢复密钥。否则你可能无法访问磁盘上的数据。此外，Windows Hello PIN 也会被重置。

**E-0523** — TPM 验证失败：缺少 EkCert（Missing EkCert）。

- 解决办法：与 E-0522 相同。

**E-0524** — TPM 验证失败：未能加载玩家的 TPM 证书。

- 解决办法：重装 EAC：在游戏文件夹中运行 EasyAntiCheat_EOS_Setup.exe，并选择 “Repair”。如果没有帮助，再按 E-0522 的步骤操作。

**E-0530** — Easy Anti-Cheat 未能与 TPM 通信。

- 解决办法：先按 E-0531 的步骤操作。若仍然出错，复制错误窗口里的文字发给支持。

**E-0531** — TPM 验证失败：无法与 tpm 通信（Unable to communicate with tpm）。

1. 检查 TPM 状态：按 Win+R，输入 `tpm.msc`。应显示 “The TPM is ready for use”。如果提示找不到兼容的 TPM，说明它在 BIOS 中被关闭了。
2. 在 BIOS/UEFI 中启用 TPM。不同系统的选项名称可能不同——寻找 “AMD fTPM”、“Intel PTT”、“Security Device Support” 或 “TPM Device” 这类说法。
3. 从主板制造商网站更新 BIOS 和芯片组驱动程序。
4. 检查 TPM 服务：按 Win+R，输入 `services.msc`，确认 “TPM Base Services”（TBS）服务正在运行。
5. 重启电脑。

**E-0532** — TPM 验证失败：未能创建 TPM 质询（Failed to create TPM challenge）。

- 解决办法：重启电脑，并在 tpm.msc 中检查 TPM 状态。若仍然出错，按 E-0531 的步骤操作。

## 其他（Other）

摘自 [Other](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1402-other/)：

**E-0601** — 未检测到基本输入设备（键盘和鼠标）。这种错误常见于通过远程桌面或云串流游玩时。

- 解决办法：启动游戏前，把实体键盘和鼠标直接接到电脑上，并避免远程访问会话。

**E-0904** — 意外的游戏内部错误。

- 解决办法：重启游戏。若仍然出错，复制错误窗口里的文字发给支持。

## 如果这些步骤仍无效

上述文章多次写明：若错误仍然出现，请复制错误窗口里的文字发给支持。联系方式见本站的[支持与反馈页面](/zh/guides/support-and-feedback/)，以及[如何联系支持、找到官方社区？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1381-how-do-i-contact-support-and-find-official-communities/)（支持邮箱：**robrun.support@kefircyprus.com**）。

我们不会列出非官方的错误代码对照表，也不会补充官方文章里没有的 BIOS 设置或命令。

<div class="sources">

## 来源

- [错误代码指南（Error Code Guide）](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/)（帮助中心栏目）
- [Network and data](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1398-network-and-data/)（#1398）
- [Game version and files](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1399-game-version-and-files/)（#1399）
- [Account and authorization](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1400-account-and-authorization/)（#1400）
- [Anti-Cheat](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1401-anti-cheat/)（#1401）
- [Other](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1402-other/)（#1402）
- [Update](https://store.steampowered.com/news/app/4262460/view/1851095567578528)（2026 年 12 月 4 日）
- [Which Server should you choose and how to get access?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1396-which-server-should-you-choose-and-how-to-get-access/)

</div>
