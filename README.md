<!--
  The cards in assets/ are drawn by scripts/build_assets.py. Every Monday
  .github/workflows/refresh.yml redraws them and rewrites the generated
  blocks below (between the start/end markers), so edit around those.
-->

<a href="https://majid.ninja">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="A terminal runs whoami and systemctl status majid: Majid Ali, DevOps engineer, server master and security expert in Ramallah. majid.service keeps servers up and attackers out, active since 2023. Next to it, a server rack with blinking lights.">
  </picture>
</a>

<p align="center">
  <a href="https://majid.ninja"><img alt="majid.ninja" src="https://img.shields.io/badge/majid.ninja-0d1117?style=for-the-badge&logo=gnubash&logoColor=3fb950"></a>
  <a href="https://gitlab.com/majidninja"><img alt="GitLab" src="https://img.shields.io/badge/GitLab-0d1117?style=for-the-badge&logo=gitlab&logoColor=FC6D26"></a>
</p>

### Hi, I'm Majid 👋

I run servers and keep them running. That means DevOps, Linux, and a fair amount of security work, because a server that's up but owned isn't really up.

- **Day to day:** deploys, CI pipelines, hardening boxes, and reading logs at hours when nobody should be reading logs.
- **Lately:** building [Wharfterm](https://github.com/majidninja/wharfterm), a terminal and remote-access client in Rust, and small Rust tools for the problems I keep running into on Linux machines.
- **Ask me about:** Linux servers, CI/CD, locking down SSH, or why the thing that worked yesterday doesn't work today.

<!-- stats-card:start -->
<a href="https://github.com/search?q=author%3Amajidninja+is%3Apr+is%3Amerged+-user%3Amajidninja&amp;type=pullrequests">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
    <img src="assets/stats-light.svg" width="100%" alt="24 pull requests merged into 8 other people's repositories. 533 contributions in the last year. 5 of my own public repos with 10 stars. Latest releases: rotcheck v1.4.0, whatchanged v0.2.0. Data as of 2026-12-28.">
  </picture>
</a>
<!-- stats-card:end -->

## Things I've built

**[Wharfterm](https://github.com/majidninja/wharfterm)** &nbsp;
[![release](https://img.shields.io/github/v/release/majidninja/wharfterm?style=flat&logo=github&label=release&color=3fb950)](https://github.com/majidninja/wharfterm/releases/latest)<br>
One harbor for all your servers. SSH, SFTP, tunnels, RDP and VNC desktops, serial, Telnet and local shells in one fast native app for Linux, Windows and macOS, written in Rust. Post-quantum SSH out of the box, `sudo` and `su` passwords filled from the system keychain, and no paid edition.

<a href="https://github.com/majidninja/wharfterm">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/majidninja/wharfterm/main/docs/images/home-light.png">
    <img src="https://raw.githubusercontent.com/majidninja/wharfterm/main/docs/images/home.png" width="100%" alt="Wharfterm's start page: a radar of the saved servers, this computer's load and listening ports, and a card for each session">
  </picture>
</a>

**[whatchanged](https://github.com/majidninja/whatchanged)** &nbsp;
[![release](https://img.shields.io/github/v/release/majidninja/whatchanged?style=flat&logo=github&label=release&color=3fb950)](https://github.com/majidninja/whatchanged/releases/latest)<br>
Something on your Linux box broke and it worked yesterday. `whatchanged --since yesterday` puts package upgrades, edited configs, new services and cron changes on one timeline, so you can see what moved. Read-only, no daemon, no network.

**[whatchanged-action](https://github.com/majidninja/whatchanged-action)** &nbsp;
[![release](https://img.shields.io/github/v/release/majidninja/whatchanged-action?style=flat&logo=github&label=release&color=3fb950)](https://github.com/majidninja/whatchanged-action/releases/latest)<br>
The same idea for CI: a GitHub Action that shows what a job changed on its runner (packages, `/etc`, systemd, cron). Useful when a pipeline passes and then the next one mysteriously doesn't.

**[rotcheck](https://github.com/majidninja/rotcheck)** &nbsp;
[![release](https://img.shields.io/github/v/release/majidninja/rotcheck?style=flat&logo=github&label=release&color=3fb950)](https://github.com/majidninja/rotcheck/releases/latest)<br>
Disks flip bits quietly, and you usually find out years later when an old photo won't open. rotcheck records a checksum for every file in the folders you care about and tells you what went missing, changed or rotted. Offline, zero dependencies, `sha256sum`-compatible manifests.

## Upstream

Merged pull requests in other people's projects. This table updates itself every week.

<!-- upstream:start -->
| Project | Merged PRs | Most recent |
| --- | --- | --- |
| [CrossGL/crosstl](https://github.com/CrossGL/crosstl) | 4 | [#4602](https://github.com/CrossGL/crosstl/pull/4602) Test CUDA arithmetic on constant-buffer vector members |
| [wmentor/go-magnetar](https://github.com/wmentor/go-magnetar) | 1 | [#355](https://github.com/wmentor/go-magnetar/pull/355) feat(mask): mask credit card numbers |
| [AndreaBozzo/dataprof](https://github.com/AndreaBozzo/dataprof) | 12 | [#1261](https://github.com/AndreaBozzo/dataprof/pull/1261) fix(metrics): hold a literal that underflows f64 as written (#1182) |
| [nikhilb2/simple-invoicing-free-gst-billing-software](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software) | 1 | [#617](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software/pull/617) fix(backend): sort GSTR-1 Table 13 document numbers naturally |
| [skdas20/VaultX](https://github.com/skdas20/VaultX) | 3 | [#17](https://github.com/skdas20/VaultX/pull/17) fix(storage): tighten an existing vault directory and file to owner-only |
| [ludo-technologies/pyscn](https://github.com/ludo-technologies/pyscn) | 1 | [#864](https://github.com/ludo-technologies/pyscn/pull/864) fix: report clone fragment complexity (#860) |
| [ansible/receptor](https://github.com/ansible/receptor) | 1 | [#1612](https://github.com/ansible/receptor/pull/1612) fix(receptorctl): ignore leading v when comparing versions |
| [storytold/pdfcraft](https://github.com/storytold/pdfcraft) | 1 | [#3325](https://github.com/storytold/pdfcraft/pull/3325) Rail: scroll the panel buttons above the page navigation in short windows (#3282) |
<!-- upstream:end -->

## Off the keyboard

Well, mostly still on it.

- **Bash scripts for fun.** If I do something twice, the third time is a script. Some of them are even a good idea.
- **Hardware.** I build, fix and upgrade machines, and I'd rather open the case than open a ticket.
- **Gaming.** Same rule as production: low latency, high uptime, and blame the network when I lose.

```bash
while true; do coffee && deploy || rollback; sleep 8h; done
```

<p align="center">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=majidninja&label=visitors%20since%20last%20reboot&color=3fb950&style=flat">
</p>
