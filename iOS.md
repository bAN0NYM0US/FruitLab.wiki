# iOS — pocket control

The iPhone is the pocket-sized control surface for the FruitLab Mac host: monitoring, remote access, and streaming from anywhere. See the repository's [`iOS.md`](https://github.com/bAN0NYM0US/FruitLab/blob/main/iOS.md) alongside this page.

## Role in the setup

| Role | Device | Mode |
| :--- | :--- | :--- |
| **Pocket & Tablet Control** | iPhone | Always-on / mobile — Shortcuts, SSH, remote dashboards, Moonlight/Steam Link |

## Companion apps on iOS

| Companion App | Host Service | Purpose |
| :--- | :--- | :--- |
| **Moonlight** | Sunshine | Low-latency remote desktop & game streaming |
| **SwiftServer** | OpenSSH Server | System stats monitoring, Docker management, & remote SSH |
| **Helmarr** | *Arr Docker Stack | Media library management and content requests |
| **Conduit** | Open WebUI / Strata | Cross-device synced mobile & desktop LLM chat interface |
| **HermesPilot** | Hermes Agent | Mobile control & triggers for automation tasks |

Typical workflows: check the Mac host's stats and Docker services in SwiftServer, request media in Helmarr, chat with the local LLM through Conduit/Open WebUI, trigger Hermes Agent automations from HermesPilot, and stream the desktop or a game with Moonlight — all over LAN or Tailscale.

Back to [[Home]]. Related: [[macOS]] · [[iPadOS]]
