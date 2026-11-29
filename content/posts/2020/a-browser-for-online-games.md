---
type: "post"
title: "A browser for online games"
description: "This is a browser tool to fetch details about a gaming server. It will return the list of players with their scores, and then other details such as mod and map etc."
date: 2021-01-01T17:29:22Z
author: "Jon"
tags: ["project", "games"]
---
During the first COVID-19 lockdown in the UK, everyone started getting sentimental about stuff, and many ended up playing old games. We were no different, and ended up with a Quake 3 and an Unreal Tournament server running on a Raspberry Pi.

As a result, I dug out the source code for a desktop app that I ported to C# WinForms many years ago (but originally built in VB6 many years earlier than that!), and thought of ways I could bring it into the modern world somewhat.

The general gist is that it's an app that will fetch details about a gaming server. It will return the list of players with their scores, and then other details such as mod and map etc.

Initially it only supported Quake III Arena, but I've since added support for the original Unreal Tournament before starting to look into getting it working with the Steam protocol for Quake Live etc.

I started with the core engine of the tool, migrating the logic to a .NET WebApi with a React UI, with the end goal being to run this in Docker on a Raspberry Pi, but my homelab grew, and I ended up converting the Dockerfile to build for x86 instead.

As the periods of lockdown ended, the UI never really took off as there was less time for playing old games, so this ended up being parked. But the code might be useful for someone out there!

### Links

[Github](https://github.com/jonifen/GameBrowser/)