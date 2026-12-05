---
layout: guide.njk
lang: zh
translationKey: troubleshooting
order: 8
title: 故障排除、错误代码和与好友联机
shortTitle: 故障排除
description: 官方给出的加载问题、错误代码、Easy Anti-Cheat、崩溃，以及好友在其他服务器时的处理方法。
permalink: /zh/guides/troubleshooting/
---

来源核对日期：2026 年 12 月 4 日（verified as of December 4, 2026，美国东部时间）。如果这些步骤仍无法解决，Kefir 建议联系支持。帮助中心在[如何联系支持、找到官方社区？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1381-how-do-i-contact-support-and-find-official-communities/)中公布的邮箱是 **robrun.support@kefircyprus.com**。

## 游戏无法加载、卡顿或崩溃

[游戏无法加载或一直卡顿](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1376-the-game-won-t-load-or-keeps-freezing-what-should-i-do/)写明：检查网络连接，同时重启游戏和 Steam，并更新显卡驱动。在 Steam 中进入 **Properties → Installed Files → Verify integrity of game files**（属性 → 已安装文件 → 验证游戏文件完整性）。

[如果游戏崩溃](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1379-what-should-i-do-if-the-game-crashes/)，请关闭不用的程序并重启电脑。若仍然崩溃，向支持提交你的电脑配置、崩溃经过，以及错误信息原文。

如果**一移动鼠标帧数就骤降**（静止时却很流畅），帮助中心文章 [What should I do if my FPS drops drastically when moving the mouse?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1383-what-should-i-do-if-my-fps-drops-drastically-when-moving-the-mouse/) 称原因是鼠标回报率（polling rate）过高，建议在鼠标配置软件里调低 “Polling Rate”。完整步骤见本站的[语音、红屏与鼠标掉帧页面](/zh/guides/voice-chat-red-screen-fps-drop/)。我们不会补充非官方的注册表或配置文件做法。

如果**屏幕变红**，[帮助中心](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1385-what-should-i-do-if-the-screen-turns-red/)说：打开游戏设置，进入 Graphics（图形）分页，关闭 HDR；后续步骤（重装游戏、更新显卡驱动、仍无效再联系客服）见本站的[语音、红屏与鼠标掉帧页面](/zh/guides/voice-chat-red-screen-fps-drop/)。

如果出现 **Failed to load il2cpp**，帮助中心的步骤是：在 Steam 中验证游戏文件完整性；重装游戏；关闭杀毒软件；确认 Steam 客户端是最新版；并确认已安装最新的 Windows 安全更新（可在 Windows Update 中查看）。

如果**语音聊天**无法使用，[帮助中心](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1387-what-should-i-do-if-voice-chat-is-not-working/)说先检查电脑设置里是否已授予游戏麦克风权限。全部八个官方步骤见本站的[语音、红屏与鼠标掉帧页面](/zh/guides/voice-chat-red-screen-fps-drop/)。

## Easy Anti-Cheat

Steam 商店页写明，《ROB RUN》使用**内核级** Easy Anti-Cheat。帮助中心文章[什么是 Easy Anti-Cheat？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1380-what-is-easy-anti-cheat/)说，EAC 用于防止作弊，使用作弊将导致**永久封禁**。如果遇到 EAC 错误，请向支持发送截图和你的 UID。

2026 年 11 月 23 日，Kefir 发布了 [Anti-Cheat Measures and Servers](https://store.steampowered.com/news/app/4262460/view/1849827110441426)：迄今已封禁超过 20 万个账号，正在研究硬件封禁，并计划单独开设需要最低刑期（Jail Time）或一定游戏内消费累计才能进入的服务器。帮助中心另有一篇 [ROB RUN Ban Policy](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1384-rob-run-ban-policy/)（封禁时长与申诉）。两者的要点见[反作弊与封禁](/zh/guides/anti-cheat-bans/)。

2026 年 12 月 1 日，[ROB RUN: Update](https://store.steampowered.com/news/app/4262460/view/1850460853003599) 公告上线了单独的限制服务器：视服务器不同，进入条件是刑期至少 500 年，或游戏内消费累计至少 17.99 美元；设备还必须开启 TPM 2.0 和安全启动（Secure Boot）。详见[反作弊与封禁](/zh/guides/anti-cheat-bans/)。

## 错误代码

以 2026 年 12 月 4 日（美国东部时间）的核对为准，Kefir 把官方错误代码放在了帮助中心的专门栏目[错误代码指南（Error Code Guide）](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/)（文章 1398–1402）。旧文[出现错误代码该怎么办？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1377-what-should-i-do-if-i-get-an-error-code/)（#1377）在该次核对时返回 HTTP 404。完整官方原文，包括旧表里没有的 TPM 2.0 和安全启动（Secure Boot）长步骤（E-0510–E-0532），见本站的[官方错误代码页](/zh/guides/error-codes/)。如果你的代码不在其中，请复制错误窗口里的文字发给支持，不要轻信非官方对照表。

[2026 年 12 月 4 日的更新](https://store.steampowered.com/news/app/4262460/view/1851095567578528)还提到“改进了连接性能”、提高了“游戏设置里的最低画质选项”（未公布新的最低值），以及“进入 Seasoned servers 时，如果游戏检测到 TPM 2.0 或安全启动错误，会显示更详细的提示”。关于 Seasoned 与 Veterans 这两个名称，见[反作弊与封禁](/zh/guides/anti-cheat-bans/)。

该栏目目前记载的代码简述如下：

| 代码 | 帮助中心的说明 |
| --- | --- |
| E-0101 / E-0110 | 游戏无法连接到服务器以下载配置或启动数据。通常由网络中断或临时访问限制引起。 |
| E-0102 | 数据下载出错，或在到达电脑途中被拦截。常见于访客网络或杀毒 / 防火墙干扰。 |
| E-0124 | 游戏资源加载系统内部错误。请在 Steam 中验证文件完整性。 |
| E-0201 | 与游戏服务器的连接中断且未能恢复。请检查连接并重启游戏。 |
| E-0202 | 认证服务器没有响应。 |
| E-0301 / E-0302 | 游戏版本过旧（尚未下载最新补丁，或自动更新被推迟）。请关闭游戏，重启 Steam，并更新。 |
| E-0303 / E-0304 | 游戏数据下载损坏，或与当前版本不匹配。 |
| E-0401 | Steam 账户认证失败（与认证服务器的连接中断，或游戏在离线模式下启动）。 |
| E-0403 / E-0404 | 认证问题（Epic Online Services）。 |
| E-0405 | Steam 没有响应，或杀毒软件拦截了游戏的系统库。 |
| E-0406 | Steam 拒绝认证。 |
| E-0407 | Steam 认证错误。 |
| E-0408 | Steam 认证请求超时。 |
| E-0501 / E-0502 | Easy Anti-Cheat 未运行、已损坏，或被第三方软件拦截。 |
| E-0503 | Easy Anti-Cheat 安全违规。 |
| E-0510–E-0532 | Easy Anti-Cheat 无法验证安全启动、系统启动日志（Measured Boot）或 TPM。官方逐步说明见[错误代码页](/zh/guides/error-codes/)。 |
| E-0601 | 未检测到基本输入设备（键盘和鼠标）。常见于远程桌面或云串流。 |
| E-0904 | 意外的游戏内部错误。请重启游戏；若仍然出现，复制错误文字发给支持。 |

## 好友在其他服务器时如何会合

[好友在其他服务器时如何组队？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1382-how-to-invite-a-friend-to-a-party-if-it-says-they-are-on-another-server/)写明：打开**世界地图**（global map），选择**监狱**（Prison），点击 **“Surrender to Feds”**（向联邦投降）。进入后，在监狱里切换到好友的服务器，并重新发送组队邀请。

[2026 年 11 月 20 日的更新](https://store.steampowered.com/news/app/4262460/view/1849827110432538)把在线好友显示到了服务器列表，方便查看他们已经在哪一台服务器。在[11 月 13 日的问答](https://store.steampowered.com/news/app/4262460/view/1849192144187218)里，Kefir 承认现在换服不便（必须投降并回到监狱），并表示计划让选服更简单。

## 配置要求

如果游戏完全无法启动，请先确认你满足[官方配置要求](/zh/guides/what-is-rob-run/#system-requirements)。

<div class="sources">

## 来源

- [故障排除与支持](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/140-troubleshooting-and-support/)
- [游戏无法加载或一直卡顿](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1376-the-game-won-t-load-or-keeps-freezing-what-should-i-do/)
- [错误代码指南（Error Code Guide）](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/141-error-code-guide/)
- [Update](https://store.steampowered.com/news/app/4262460/view/1851095567578528)（2026 年 12 月 4 日）
- [游戏崩溃了怎么办？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1379-what-should-i-do-if-the-game-crashes/)
- [什么是 Easy Anti-Cheat？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1380-what-is-easy-anti-cheat/)
- [ROB RUN Ban Policy](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1384-rob-run-ban-policy/)
- [Error: Failed to load il2cpp](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1386-error-failed-to-load-il2cpp/)
- [好友在其他服务器时如何组队？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1382-how-to-invite-a-friend-to-a-party-if-it-says-they-are-on-another-server/)
- [如何联系支持、找到官方社区？](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1381-how-do-i-contact-support-and-find-official-communities/)
- [Steam 上的 ROB RUN](https://store.steampowered.com/app/4262460/ROB_RUN/)
- [2026 年 11 月 20 日更新说明](https://store.steampowered.com/news/app/4262460/view/1849827110432538)
- [Anti-Cheat Measures and Servers](https://store.steampowered.com/news/app/4262460/view/1849827110441426)（2026 年 11 月 23 日）
- [Answering Your Most Frequently Asked Questions](https://store.steampowered.com/news/app/4262460/view/1849192144187218)

</div>
