---
layout: guide.njk
lang: zh
translationKey: streamer-mode
order: 20
title: "主播模式与 OBS / Streamlabs 联动：帮助中心怎么说"
shortTitle: 主播模式
description: 《ROB RUN》的主播模式会隐藏哪些信息、在哪里开启、2026 年 12 月 1 日加入的 OBS Studio 与 Streamlabs Desktop 联动怎么设置，以及它不会隐藏什么。
permalink: /zh/guides/streamer-mode/
---

本页整理帮助中心条目 [What is Streamer Mode?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1389-what-is-streamer-mode/)（位于“入门”Getting Started 分区）以及 Steam 上的 [2026 年 12 月 1 日更新公告](https://store.steampowered.com/news/app/4262460/view/1850460853003599)。来源核对日期：2026 年 12 月 1 日（verified as of December 1, 2026，美国东部时间）。本站为非官方粉丝站点；如官方条目有变，以官方为准。

## 主播模式是做什么的

帮助中心说，主播模式（Streamer Mode）用来“隐藏可能让观众识别出你所在服务器、定居点（settlement）或基地位置的信息”。12 月 1 日的更新说，Kefir 在主播模式中“扩大了对定居点数据的隐藏”，并“加入了与 OBS Studio 和 Streamlabs Desktop 的实验性联动”：打开某些界面时，游戏现在可以自动触发直播遮罩。

## 如何开启

条目给出的路径是 **Settings → Social → Streamer Mode**（设置 → 社交 → 主播模式）。

## 不连接 OBS 或 Streamlabs 时的效果

帮助中心说，不连接直播软件时，主播模式会：

- 在各种窗口和通知中，把你的 UID、服务器标识和定居点名称替换为 “Hidden”；
- 从全局地图（global map）上移除你的住所、队友的住所和位置，以及收税点（tax collection points）的标记；
- 遮盖通过快捷栏（quick access panel）打开的房产记录和销售中心记录；
- 打开全局地图时完全缩小，不以你的基地为中心；
- 为你关闭载具中的电台播放，并隐藏开启电台的按钮。

### 不会隐藏的内容

条目提醒：**服务器选择列表里的服务器名称仍然可见**；设置中的 **“Copy Server ID”**（复制服务器 ID）按钮复制的仍是真实标识，包括地区。直播时请自己避免把服务器列表和这个按钮露出来。

## OBS Studio 或 Streamlabs 联动（实验性）

帮助中心说，联动可以在需要向观众隐藏敏感信息时，让游戏自动在 OBS 或 Streamlabs 中启用你选定的源（source）。观众看到的是盖在游戏画面上的这个源，而你自己照常看到游戏。如果连接断开，或切换场景时出了问题，游戏内置的隐私保护会自动开启。12 月 1 日的公告称这一联动为**实验性**功能。

条目说，在 **Settings → Social → Streamer Mode** 中：

1. 开启主播模式。
2. 在 **Provider** 一栏选择 OBS 或 Streamlabs。
3. 填写连接设置：**IP address**（连接直播软件用的地址）、**Port**（连接端口）、**Secret**（密码或连接密钥），以及 **Source**（要盖在游戏画面上的源的准确名称）。

要关闭联动，在 Provider 一栏选择 **None**。

### 在 OBS Studio 中开启 WebSocket

条目给出的步骤：

1. 打开 **Service → WebSocket Server Settings**（这是帮助中心对 OBS 菜单的写法）。
2. 在 “Plugin Settings” 部分，勾选 **Enable WebSocket server**。
3. 点击 **Show connection details**，弹出的窗口里有填写游戏设置所需的全部信息。
4. 模糊效果可以用任何源，设置方式完全由你决定；条目提到可以选用 OBS 的 Composite Blur 插件。
5. 在游戏设置中填好这些信息。

### 在 Streamlabs 中开启第三方连接

1. 点击右上角的齿轮图标打开设置窗口。
2. 进入 **Mobile → Third Party Connections**，开启 **Allow third party connections**。
3. 在游戏设置中填好所需信息。条目说 **API Token** 就是用于连接的密钥。

## 官方未说明的内容

官方文字没有列出具体哪些界面会触发遮罩，没有给出默认端口号，也没有说明是否支持其他直播软件。我们不做猜测。联动出问题时，联系 Kefir 的方法见[客服与反馈指南](/zh/guides/support-and-feedback/)。同一次更新的其他改动见[更新日志](/zh/guides/updates-and-patch-log/)，定居点基础知识见[定居点所有权指南](/zh/guides/settlement-ownership/)。

<div class="sources">

## 来源

- [帮助中心：What is Streamer Mode?](https://kefirgames.helpshift.com/hc/en/14-rob-run/faq/1389-what-is-streamer-mode/)
- [ROB RUN: Update](https://store.steampowered.com/news/app/4262460/view/1850460853003599)（2026 年 12 月 1 日）

</div>
