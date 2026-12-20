# macOS — the host node

On a FruitLab setup the Mac is not just a client: it is the always-on server everything else reaches. See the repository's [`macOS.md`](https://github.com/bAN0NYM0US/FruitLab/blob/main/macOS.md) alongside this page.

## Primary node

| Role | Example hardware | Mode |
| :--- | :--- | :--- |
| **Primary Node / Server** | Mac mini / Mac Studio — M-series, 32GB+ unified memory, NVMe / NAS | 24/7 (sleep prevented) |
| **Mobile Workstation** | MacBook Pro / MacBook Air | On-demand: local dev, portable AI testing, SSH/Tailscale client |

## What runs on the Mac

- **Homelab Services** — containers, DNS, backups, media (the `*Arr` Docker stack behind Helmarr).
- **Local AI Runtime** — unified-memory inference with MLX / Ollama; **Strata** is the local LLM engine with RAM and SSD cache for large models, served to Open WebUI / Conduit clients.
- **Coding Stack** — editors, runtimes, CLI, Git.
- **Gaming** — native macOS games and translation layers, streamed out with Sunshine → Moonlight.

## Companion apps hosted from macOS

| Companion App | Host Service | Purpose |
| :--- | :--- | :--- |
| **Moonlight** | Sunshine | Low-latency remote desktop & game streaming |
| **SwiftServer** | OpenSSH Server | System stats monitoring, Docker management, & remote SSH |
| **Helmarr** | *Arr Docker Stack | Media library management and content requests |
| **Conduit** | Open WebUI / Strata | Cross-device synced mobile & desktop LLM chat interface |
| **Hermes Desktop** | Hermes Agent | Desktop client for agentic automation workflows |
| **Strata** | LLM | Local LLM engine with RAM and SSD cache for large models |

Full catalog (Mac App Store, Homebrew CLI & casks, standalone installers): see the [README](https://github.com/bAN0NYM0US/FruitLab#readme).

Back to [[Home]]. Related: [[iOS]] · [[iPadOS]]
