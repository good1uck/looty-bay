---
layout: guide.njk
lang: zh
translationKey: voice-chat-red-screen-fps-drop
order: 17
title: "语音聊天没声音、屏幕变红、移动鼠标掉帧：官方解决步骤"
shortTitle: 语音、红屏与鼠标掉帧
description: 《ROB RUN》三个常见问题的帮助中心官方完整步骤：语音聊天无法使用、屏幕变红（HDR），以及一移动鼠标帧数就掉到个位数（回报率过高）。
permalink: /zh/guides/voice-chat-red-screen-fps-drop/
---

本页整理了 Kefir 帮助中心[故障排除与支持（Troubleshooting and Support）](https://kefirgames.helpshift.com/hc/en/14-rob-run/section/140-troubleshooting-and-support/)栏目里的三篇短文，按原顺序列出全部步骤。我们不添加任何自己的做法：不改注册表、不改配置文件，也不推荐第三方“提帧”工具。来源核对日期：2026 年 12 月 4 日（verified as of December 4, 2026，美国东部时间）。本站是非官方粉丝站；如果官方文章有改动，以官方文章为准。

无法加载、崩溃、错误代码和 Easy Anti-Cheat 等问题，请看[故障排查指南](/zh/guides/troubleshooting/)。

## 语音聊天无法使用

文章 [What should I do if voice chat is not working?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1387-what-should-i-do-if-voice-chat-is-not-working/) 给出的步骤如下：

1. 检查电脑设置里是否已为游戏开启**麦克风权限**（microphone permissions）。
2. 检查游戏内设置里是否选中了**正确的麦克风**，并确认开启了合适的**语音聊天模式**（voice chat mode）。
3. 重启游戏。
4. 检查网络连接是否稳定。
5. 关闭可能影响网络连接的第三方软件。
6. 把 ROB RUN 加入杀毒软件和防火墙的例外（白名单）列表。
7. 直接通过 Steam 启动游戏。
8. 验证游戏文件完整性。文章为此给出了 [Steam 客服的官方说明](https://help.steampowered.com/zh-cn/faqs/view/0C48-FCBD-DA71-93EB)。

文章没有说明有哪几种语音聊天模式，也没说它们在设置菜单的哪个位置，所以我们也不写。

另外，[2026 年 12 月 4 日的更新](https://store.steampowered.com/news/app/4262460/view/1851095567578528)写明：“Now players cannot communicate through the voice channel while they are hiding, e.g. inside a wardrobe or a dumpster”，即玩家在躲藏时（例如躲在衣柜 wardrobe 或垃圾箱 dumpster 里）不能通过语音频道交流。这是一条游戏规则，不是排障步骤。公告没有说明这是否适用于所有地点，除衣柜和垃圾箱外也没有列出其他藏身处，因此我们不做补充。

[2026 年 11 月 17 日更新说明](https://store.steampowered.com/news/app/4262460/view/1849458702693254)还规定：没有地块、或尚未累计任何刑期（Jail Time）的玩家，在监狱（Prison）和 Lenny’s Motel 中不能使用语音聊天。见[刑期指南](/zh/guides/jail-time/)。

## 屏幕变红

文章 [What should I do if the screen turns red?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1385-what-should-i-do-if-the-screen-turns-red/) 给出的步骤如下：

1. 打开游戏设置，进入**图形**（Graphics）分页，**关闭 HDR**。
2. 重新安装游戏。
3. 到显卡厂商官网下载并安装最新的显卡驱动。

如果问题仍然存在，文章建议联系客服团队。联系方式见本站的[客服与反馈页面](/zh/guides/support-and-feedback/)。

## 一移动鼠标帧数就骤降

文章 [What should I do if my FPS drops drastically when moving the mouse?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1383-what-should-i-do-if-my-fps-drops-drastically-when-moving-the-mouse/) 说的是这种情况：站着不动时游戏很流畅，但每次移动鼠标都会卡顿，帧数掉到**个位数**。文章称，原因是**鼠标回报率（polling rate）过高**。

1. 打开鼠标的驱动/配置软件（文章举例 Logitech、Razer、Bloody 等），找到 **“Polling Rate”**（回报率）设置并调低。
2. 如果仍然卡顿：更新显卡驱动、更新 BIOS（文章特别提到“尤其是使用第 13 代或第 14 代 Intel 处理器时”），并关闭 Discord、GeForce Experience 等第三方游戏内覆盖层（overlay）。

## 官方未说明的内容

这些文章没有给出推荐的回报率数值、具体的驱动或 BIOS 版本，也没有除“关闭 HDR”以外的红屏处理办法。我们也没有找到 Kefir 关于这些问题是否会在补丁中修复的说明。以上内容我们都不猜测。

<div class="sources">

## 来源

- [Update](https://store.steampowered.com/news/app/4262460/view/1851095567578528)（2026 年 12 月 4 日）
- [2026 年 11 月 17 日更新说明](https://store.steampowered.com/news/app/4262460/view/1849458702693254)
- [What should I do if voice chat is not working?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1387-what-should-i-do-if-voice-chat-is-not-working/)（Kefir 帮助中心）
- [What should I do if the screen turns red?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1385-what-should-i-do-if-the-screen-turns-red/)（Kefir 帮助中心）
- [What should I do if my FPS drops drastically when moving the mouse?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1383-what-should-i-do-if-my-fps-drops-drastically-when-moving-the-mouse/)（Kefir 帮助中心）
- [Steam 客服：验证游戏文件完整性](https://help.steampowered.com/zh-cn/faqs/view/0C48-FCBD-DA71-93EB)（语音聊天文章中给出的链接）

</div>
