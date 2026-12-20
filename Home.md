# FruitLab

> Turn macOS and iOS/iPadOS into an always-on homelab, local AI node, development workstation, and gaming setup.

**FruitLab** documents how to get maximum utility out of Apple hardware without fighting the OS. Instead of treating a Mac strictly as a laptop or desktop client, this wiki covers running self-hosted services, local inference workloads, containerized/local dev environments, and low-latency game streaming — paired with iPhone and iPad workflows for remote monitoring, control, and on-the-go access.

- Project page: https://bAN0NYM0US.github.io/FruitLab/
- Repository: https://github.com/bAN0NYM0US/FruitLab

## The four pillars

- **Homelab & Networking** — self-hosted services, containers, DNS, backups, and media on an always-on Mac.
- **Local AI** — local inference workloads (Unified Memory / MLX / Ollama) and LLM engines such as Strata.
- **Coding & DevOps** — editors, runtimes, CLI tooling, and Git.
- **Gaming & Streaming** — native macOS gaming, translation layers, and low-latency streaming via Moonlight / Sunshine.

## By platform

- [[macOS]] — the host node: primary server, services, AI runtime, coding stack, gaming.
- [[iOS]] — pocket control: monitoring, SSH, dashboards, Moonlight, Shortcuts.
- [[iPadOS]] — tablet control: remote dashboards and sessions at a glance.

In the repository, the same split lives in `macOS.md`, `iOS.md`, and `iPadOS.md` next to the [README](https://github.com/bAN0NYM0US/FruitLab#readme), whose Ecosystem & Companion Apps table and Hardware & Architecture sections are the source material for these pages.

## Reference architecture

```text
[iPhone / iPad] ──(Tailscale / LAN)──► [macOS Host Node]
                                           ├── Homelab Services (Containers, DNS, Backups, Media)
                                           ├── Local AI Runtime (Unified Memory / MLX / Ollama)
                                           ├── Coding Stack (Editors, Runtimes, CLI, Git)
                                           └── Gaming (Native macOS, Translation Layers, Streaming)
```

| Role | Device | Mode |
| :--- | :--- | :--- |
| **Primary Node / Server** | Mac mini / Mac Studio (M-series, 32GB+ unified memory, NVMe / NAS) | 24/7, sleep prevented |
| **Mobile Workstation** | MacBook Pro / MacBook Air | On-demand dev, portable AI testing, SSH/Tailscale client |
| **Pocket & Tablet Control** | iPhone / iPad | Always-on / mobile: Shortcuts, SSH, dashboards, Moonlight/Steam Link |

## Community

- YouTube: https://www.youtube.com/@frozennorthproductions
- Discord: https://discord.gg/nW6XkHmd3W
- Homebrew: https://brew.sh/
