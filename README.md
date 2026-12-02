<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:21262d&height=160&section=header&text=Matin%20Mojazab%20Sanei&fontSize=34&fontColor=e6edf3&fontAlignY=38&desc=Full-Stack%20%26%20Systems-Oriented%20Developer%20%E2%80%94%20Isfahan%2C%20Iran&descSize=14&descAlignY=62&descColor=8b949e" width="100%" alt="Matin Mojazab Sanei" />

<a href="https://github.com/matinsanei">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&duration=3200&pause=1400&color=8B949E&center=true&vCenter=true&width=640&lines=20yo+undergrad+at+Isfahan+University+of+Technology;Building+calm%2C+resilient+systems+end-to-end;Writing+UI+by+hand%2C+tracing+Docker+networks%2C+verifying+Rust+under+load" alt="Typing SVG" />
</a>

</div>

---

I spend most of my nights studying at Isfahan University of Technology and trying to understand how software actually behaves once it leaves `localhost` — how frontend bundles, backend APIs, auth tokens, Docker bridge networks, edge proxies, and PostgreSQL locks lean on each other in production.

I write HTML, CSS, JavaScript, React, and Tailwind by hand, trace Node.js/TypeScript routes and auth flows, and study Rust and C++. On larger Rust, Kotlin, and C++ systems, I work as the system architect, protocol designer, and strict test and benchmark verifier alongside AI tools — measuring real cost and memory trade-offs instead of rewriting things for hype.

<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/matinsanei/matinsanei/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/matinsanei/matinsanei/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/matinsanei/matinsanei/output/github-contribution-grid-snake-dark.svg" />
  </picture>
  <br />
</div>

---

### Selected Work

| Project | Stack | Notes |
| :--- | :--- | :--- |
| **[saleor-rustify](https://github.com/matinsanei/saleor-rustify)** | `Rust` `PostgreSQL` `k6` | Cost-driven strangler-fig rewrite of Saleor core on the existing 147-table schema with zero migrations (~60.5 MB binary, ~8 MB idle RSS, ~20x read throughput in single-machine k6). |
| **[ar-cms](https://github.com/matinsanei/ar-cms)** | `Rust` `Axum` `Tokio` | Drop-in Strapi 5 replacement that hot-reloads Git-versioned JSON schemas in memory (< 4ms, ~18 MB idle RAM, 51/51 contract tests) without live-server rebuilds. |
| **[Artemis-Engine](https://github.com/matinsanei/Artemis-Engine)** & **[Artemis](https://github.com/matinsanei/Artemis)** | `TypeScript` `React` `Electron` | Visual UI canvas and in-memory React/TSX compiler & runtime for zero-build dynamic plugins. |
| **[worpen](https://github.com/matinsanei/worpen)** | `Rust` `MCP` | Multi-MCP action plane and deterministic dev backend with SQL allowlists, human approval gates, and SHA-256 hash-chained audit logs. |
| **[Chornobyl-Recall](https://github.com/matinsanei/Chornobyl-Recall)** | `C++20` `UE 5.5.4` `ENet` | Open-source snowy Battle Royale mod scaffold for S.T.A.L.K.E.R. 2 pairing a UE4SS client DLL with a 30-60Hz authoritative UDP server. |

### Field Notes & Open-Source

- **PixelStack (Production Infra):** Designed and ran a 36-container deployment (`172.20.0.0/16` isolated bridge) behind a layered edge pipeline (`Traefik` -> `HAProxy` -> `Varnish` -> `Nginx-Brotli`) with `Authelia` + `LLDAP` SSO and digest-pinned `GHCR` deploys (~1,000 SKUs, ~300k inventory units, 4 months uptime).
- **UDP-over-WebRTC Tunnel (with Mahdi Karami):** During a 100+ day internet blackout blocking standard VPNs and registries, encoded bidirectional TCP/UDP traffic into WebRTC video frames across a whitelisted university video-conferencing peer connection (`100-200 KB/s`) so we could keep pulling docs and shipping code.
- **Open-Source PRs:** [`ProjectLeonida/mandy#2227`](https://github.com/ProjectLeonida/mandy/pull/2227) (Merged — `GetDiskFreeSpaceA/W` & `GetDiskFreeSpaceExA/W` in the GTA VI Xbox-to-PC port runtime) and [`saleor/saleor-dashboard#6963`](https://github.com/saleor/saleor-dashboard/pull/6963) (Open — full Persian `fa` locale & RTL fixes).

---

### Craft & Stack

<p>
  <img src="https://img.shields.io/badge/HTML5%20%2F%20CSS3-0d1117?style=flat-square&logo=html5&logoColor=8b949e" alt="HTML5/CSS3" />
  <img src="https://img.shields.io/badge/JavaScript%20%2F%20TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=8b949e" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React%20%2F%20Next.js-0d1117?style=flat-square&logo=react&logoColor=8b949e" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-0d1117?style=flat-square&logo=tailwindcss&logoColor=8b949e" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Node.js-0d1117?style=flat-square&logo=nodedotjs&logoColor=8b949e" alt="Node.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=8b949e" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-0d1117?style=flat-square&logo=redis&logoColor=8b949e" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker%20Compose-0d1117?style=flat-square&logo=docker&logoColor=8b949e" alt="Docker" />
  <img src="https://img.shields.io/badge/Traefik%20%2F%20Nginx-0d1117?style=flat-square&logo=traefikproxy&logoColor=8b949e" alt="Traefik" />
  <img src="https://img.shields.io/badge/Rust-0d1117?style=flat-square&logo=rust&logoColor=8b949e" alt="Rust" />
  <img src="https://img.shields.io/badge/C%2B%2B20-0d1117?style=flat-square&logo=cplusplus&logoColor=8b949e" alt="C++20" />
  <img src="https://img.shields.io/badge/Linux-0d1117?style=flat-square&logo=linux&logoColor=8b949e" alt="Linux" />
</p>

<div align="center">
  <br />
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=matinsanei&show_icons=true&hide_border=true&bg_color=0d1117&title_color=e6edf3&text_color=8b949e&icon_color=58a6ff&count_private=true" alt="GitHub Stats" />
  <img height="150" src="https://streak-stats.demolab.com?user=matinsanei&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=e6edf3&sideLabels=8b949e&dates=8b949e&currStreakNum=e6edf3&sideNums=e6edf3" alt="GitHub Streak" />
</div>

---

<div align="center">
  <sub>Open to remote engineering roles and international relocation — <a href="mailto:matinsanei33@gmail.com">matinsanei33@gmail.com</a></sub>
</div>
