<p align="center"><img src="docs/icon.png" width="96" alt="PsorLink chain-link P logo"></p>

<h1 align="center">PsorLink</h1>

<p align="center"><b>Play Unreal Tournament 3 online with your friends again.</b><br>
No GameSpy. No port forwarding. No VPN. One person hosts and shares a code; everyone else pastes it and joins.</p>

<p align="center">
  <a href="https://github.com/sporaxis/psorlink/releases/latest"><b>⬇ Download the latest release</b></a> ·
  <a href="https://discord.gg/QJvjXjvgaR">Discord: help &amp; finding a game</a>
</p>

<p align="center"><img src="docs/home.png" width="380" alt="PsorLink home screen with Host a game and Join a game"></p>

## What it does

GameSpy shut down in 2014 and took UT3's online play with it. PsorLink brings it back for groups of friends:

- **Room codes.** Host a game, copy a code like `FRAG-7Q2K-XM4P`, send it to your mates. Only people with the full code can join.
- **Works behind home routers.** PsorLink connects players directly when it can, and through its relay when it can't, so nobody has to open ports.
- **Encrypted end to end**, and your IP address stays hidden unless you turn on direct connections.
- **Starts UT3 for you** on the right map, or drops you into your friend's game.
- **Room options:** all eight game types (Deathmatch, Team DM, Duel, Betrayal, CTF, Vehicle CTF, Warfare, Greed), bots, time and score limits, mutators, and map rotation.
- **Live connection stats:** ping and quality for every player, and it reconnects by itself if your connection drops.
- **Accessible:** dark, light and high-visibility themes, larger text, and screen reader support.

<p align="center"><img src="docs/room-options.png" width="380" alt="Room options: game type, next map, time limit, bots and mutators"></p>

## Getting started

You need **Windows 10 or 11** and **Unreal Tournament 3** (Steam or disc, the same version as your friends).

1. [Download the latest release](https://github.com/sporaxis/psorlink/releases/latest) and unzip it somewhere you can write to, such as your Desktop.
2. Double-click **PsorLink.exe**. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
3. **Host a game** → pick a map → **Open room** → **Copy code**, and send the code to your friends.
   Or **Join a game** → paste the code → **Join game**.

PsorLink keeps itself up to date: when a new version is out, an **Update** flag appears in the top corner.

## Is my download genuine?

Each release lists the SHA-256 fingerprint of `PsorLink.exe`. In PowerShell, in the unzipped folder:

```powershell
Get-FileHash PsorLink.exe
```

The result should match the release notes and `SHA256SUMS.txt`. Updates are signed, and PsorLink checks the signature before it installs one.

## Privacy and safety

- PsorLink never asks for admin rights and doesn't change your firewall or router.
- With direct connections off, other players never see your IP address; everything goes through the relay.
- The local log (for troubleshooting) holds no room codes or IP addresses and is never sent anywhere. You can switch it off.

## Help and community

Questions, bug reports and people to play with: **[PsorLink Discord](https://discord.gg/QJvjXjvgaR)**. In the app, **Help & community → Copy diagnostics** gives you a privacy-safe report to paste into #support.

## Licence

PsorLink is free to use. The program and its source are © Ken, all rights reserved; see [LICENSE.txt](LICENSE.txt). This repository holds releases and documentation only.

PsorLink isn't made, endorsed or supported by Epic Games. Unreal Tournament is a trademark of Epic Games, Inc.
