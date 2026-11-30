# Hi, I'm Javier Díaz (Xavi Diaz)

**Fullstack .NET developer in Stockholm** · C#, ASP.NET Core, Blazor, React, Rust · NixOS & Linux · House music DJ & producer

Trained at [Lexicon](https://www.lexicon.se/) (Systems developer .NET and AI, 2026) with two years of MSc Engineering in Media Technology at [KTH](https://www.kth.se/). Before code: 20+ years in hospitality and an international career as a DJ, music producer and radio host, so I care about how people actually use things. Interested in streaming, music distribution, audio, media, AI and digital platforms, and in terminal-centred, cross-platform Linux workflows.

**[Portfolio](https://xavidiaz.com/dev/)** · **[CV (Swedish)](https://xavidiaz.com/cv/)** · **[LinkedIn](https://www.linkedin.com/in/djxavidiaz/)** · **[xavidiaz.com](https://xavidiaz.com/)** · **[Music (xavidiaz.music)](https://xavidiaz.music/)** · **[Homelab status](https://status.xavidiaz.com/)** · **[me@xavidiaz.com](mailto:me@xavidiaz.com)**

---

### Stack

- **Languages:** C#, JavaScript / TypeScript, Python, Rust, Java, PHP, HTML / CSS, SQL
- **.NET & web:** ASP.NET Core (Web API, MVC, Identity), Blazor (WebAssembly & Web App), Entity Framework Core, YARP, React, Vite, Tailwind, Node.js
- **Testing & process:** TDD, xUnit, Moq, Jest, Scrum, Git / GitHub Projects
- **Cloud & DevOps:** Azure, GitHub Actions, Docker / Podman, ghcr.io, Cloudflare, nginx, Let's Encrypt
- **Linux & networking:** NixOS (flakes), Arch / [Omarchy](https://omarchy.org) + Hyprland, systemd, TCP/IP, DNS, DHCP, VPN (Headscale / Tailscale)

---

### Projects

Most are course and learning projects, each built to practise a specific technique. Live demos run on my self-hosted NixOS home server and reset their data.

| Project | Stack | Description |
| :--- | :--- | :--- |
| **Home server & gateway** ([status](https://status.xavidiaz.com/)) | NixOS, Nix flakes, nginx, Podman, Headscale | Raspberry Pi 5 running in production as one declarative NixOS config: router, firewall, DNS/DHCP, VPN mesh, HTTPS by SNI, push-to-deploy (GitHub Actions → ghcr.io → Podman auto-update with rollback), Nextcloud, Home Assistant, Gatus monitoring. Hosts every demo below. |
| **[Murmur](https://github.com/xavidiaz/murmur-api)** ([web](https://github.com/xavidiaz/murmur-web)) | C#, ASP.NET Core, Blazor WASM | Self-hosted, Discord-style chat: accounts, servers, text channels, real-time messages, DMs, presence and typing. In progress, tracked as user stories. |
| **[LMS](https://github.com/Lexicon-grupp4/LMS-Lexicon)** ([demo](https://lms.lab.xavidiaz.com/)) | Blazor, ASP.NET Core Web API, YARP, JWT, EF Core | Learning management system built by a team of five in sprints (Lexicon final project). Blazor backend-for-frontend with cookie auth, proxied through YARP to a JWT-issuing Web API. |
| **[MovieApi](https://github.com/xavidiaz/MovieApi-Refactor)** ([demo](https://movieapi.lab.xavidiaz.com/)) | ASP.NET Core Web API, EF Core, JWT, xUnit | REST API for movies, actors and reviews, refactored in phases: repositories, Unit of Work, services, DTOs, AutoMapper, error handling, role-based JWT auth, unit and integration tests. |
| **[Garage 2.0](https://github.com/Garage-grupp4/Garage2.0)** ([demo](https://garage.lab.xavidiaz.com/)) | ASP.NET Core MVC, Identity, EF Core | Parking garage system built by a team of four from user stories on a Kanban board: check-in/out with receipts and fees, history, statistics, role-based accounts. |
| **[Maskinpark](https://github.com/xavidiaz/Maskinpark)** ([demo](https://maskinpark.lab.xavidiaz.com/)) | Blazor WASM, .NET 10 | Dashboard for monitoring and controlling an industrial machine park, built by adding one component or layer at a time only when needed. |
| **[Lagersystem](https://github.com/xavidiaz/Ovning_9-MVC-Lagersystem)** ([demo](https://lagersystem.lab.xavidiaz.com/)) | ASP.NET Core MVC, Razor, EF Core | Storeroom inventory app with search, inventory value overview and validated CRUD. |
| **[Omarkey](https://github.com/xavidiaz/Omarkey)** | Rust, QML | KeePass picker for Omarchy: a shell overlay for search plus a separate Rust daemon that holds the decrypted vault in zeroized memory and copies passwords to the clipboard, wiping them after a few seconds. |
| **[xavidiaz.music](https://xavidiaz.music/)** | HTML, CSS, JavaScript, Zola, Cloudflare R2 | Hand-coded DJ site without frameworks: resumable audio player, stories viewer, headless-Chromium tests before every deploy, no trackers, Lighthouse 98–100. |
| **[Fritidsbanken app](https://github.com/xavidiaz/FreetidsbankenApp)** | React, Vite, Tailwind, shadcn/ui, Zustand | Prototype for borrowing sports and leisure equipment for free: browse, reserve by date and shop, QR code at pickup. |
| **[todo-cli-rust](https://github.com/xavidiaz/todo-cli-rust)** | Rust | Interactive command-line todo app persisting tasks as markdown checkboxes. |
| **[dotfiles](https://github.com/xavidiaz/dotfiles)** | Lua, Shell, GNU Stow | Omarchy (Arch + Hyprland) desktop config: Neovim, tmux, terminals, Hyprland and more. |

---

### Education & certifications

- **Lexicon**: Systems developer .NET and AI, 120 days full-time, diploma (May–Nov 2026); IT fundamentals (Mar–Apr 2026)
- **KTH Royal Institute of Technology**: MSc Engineering in Media Technology (2023–, two years completed, returning autumn 2027)
- **Komvux**: Web development, PHP, Java, network administration (2022–2023)
- **Microsoft Azure AI Fundamentals (AI-901)** (Nov 2026) · **Cisco IT Essentials** (Apr 2026)

---

<p align="center">
  <sub>Javier Díaz (Xavi Diaz, @xavidiaz) · Stockholm, Sweden · <a href="https://xavidiaz.com/dev/">xavidiaz.com/dev</a></sub>
</p>
