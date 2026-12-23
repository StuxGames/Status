<p align="center">
  <img src="https://stux.games/assets/img/games/stux-games-status.png" height="100" alt="Stux.Games Status icon">
</p>

# Stux.Games Status

### *Live status of Stux.Games' sites and servers, powered by [GitHup](https://githup.stux.group).*

**Status page:** [status.stux.games](https://status.stux.games)

<!-- A live badge: reads the overall status straight from data/summary.json. -->
[![Stux.Games status](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FStuxGames%2FStatus%2Fmain%2Fdata%2Fsummary.json&query=%24.status&label=status&style=for-the-badge)](https://status.stux.games)

## Current status

Updated by GitHup whenever the status page is rebuilt (hourly, and when a status changes).

<!-- githup:start -->
<!-- This table is written by GitHup (https://github.com/StuxGroup/GitHup); edits here are overwritten. -->

**Partial outage** · [Live status page](https://status.stux.games/)

| Group | Monitor | Status | Uptime (24 h) | Uptime (7 d) | Uptime (30 d) | Response time (24 h) |
| ----- | ------- | ------ | ------------- | ------------ | ------------- | -------------------- |
| Stux.Games | [Stux.Games](https://stux.games/) | **Down** | 96.96% | 91.25% | 95.65% | 1224 ms |
| Stux.Games | [Stux.Games Arcade](https://arcade.stux.games/) | **Down** | 96.96% | 91.25% | 91.66% | 1084 ms |
| Games | [Purrxel Parade](https://parade.purrxel.net/api/health) | **Down** | 96.96% | 91.25% | 95.81% | 772 ms |
| Games | [MultiPong](https://multipong.stux.games/api/health) | **Down** | 96.96% | 91.25% | 91.55% | 1421 ms |
| Shared | [Stux.Games Media CDN](https://global.media.stux.games/icon.png) | Up | 100.00% | 100.00% | 100.00% | 299 ms |
| Templates | [Stux.Games Gamepage](https://gamepage.stux.games/) | Up | 100.00% | 100.00% | 100.00% | 205 ms |
| Templates | [Stux.Games Soonpage](https://soonpage.stux.games/) | Up | 100.00% | 100.00% | 100.00% | 193 ms |
| Templates | [Stux.Games Maintenancepage](https://maintenancepage.stux.games/) | Up | 100.00% | 100.00% | 100.00% | 204 ms |
<!-- githup:end -->

## What's monitored

GitHup checks each monitor in [`.githup.yml`](.githup.yml) regularly. The workflow asks GitHub for a run every 5 minutes, but GitHub runs schedules best-effort and often less often (a late run checks up to 4 times, 5 minutes apart, to fill the gap), so the status page shows the real check rhythm over the last 24 hours:

- **Stux.Games:** the stux.games website, which lists every game and tool, and the arcade at arcade.stux.games
- **Games:** Purrxel Parade (formerly Purrxel Flow), through its health check at parade.purrxel.net/api/health
- **Shared:** the Stux.Games media CDN
- **Templates:** gamepage.stux.games, soonpage.stux.games and maintenancepage.stux.games

To add a site, add a monitor to the right group there (or a new group). A group can also hold `links:` instead of monitors, for sites that should be listed but not checked.

When a site goes down, GitHup opens an Issue on this repository (labelled `githup`,
`incident`, `status` and the monitor's slug) and closes it with the downtime when it recovers.
To announce planned maintenance, open an Issue yourself with the `githup` and `incident` labels
(plus the monitor's slug to link it); it shows on the status page.

## How it works

- **`.github/workflows/status.yml`** asks GitHub to run a GitHup `check` every 5 minutes (best-effort, often less often; with `fill-gaps`, up to 4 checks when the schedule is late) and commits the
  results to `data/` as `github-actions[bot]`. When a status changes, hourly, and on pushes, it
  builds the GitHup status page into `_site` (with `site-dir`), and deploys it with `actions/deploy-pages`.
- **`legal:` in `.githup.yml`** makes GitHup generate the **Boring Legal Stuff** hub at `/legal/`
  with its six sub-pages, a themed `404.html`, a `/sitemap/` page, `sitemap.xml` and `robots.txt`
  (the base URL is `site.url`). Nothing is hand-made, and the footer shows only
  **Powered by GitHup**. This repo's own `CHANGELOG.md` and `VERSION.md` are for this repo only.
- **`data/`** is the monitoring history, created by the first check. Don't edit it by hand.
- **The status table above** is written by GitHup's `readme` mode between the
  `<!-- githup:start -->` and `<!-- githup:end -->` markers. Don't edit inside them.

## Local development

```bash
./dev-server.sh                 # or dev-server.bat on Windows; add a port as the last argument
./dev-server.sh --no-dev-mode   # production rendering
./dev-server.sh --lan           # also reachable from phones on your network
```

`--lan` listens on all interfaces (`0.0.0.0`) instead of `127.0.0.1`, so a phone or another
device on your network can open it: it prints one URL per IPv4 address (usually the
`192.168.x.x` one). Allow Python through the firewall if asked.

`dev-server` generates 90 days of example data, builds the status page into `.dev/public` with
`DEV_MODE` on, with its legal pages, 404 and sitemap, and serves it at
`http://127.0.0.1:8000`. It uses GitHup from `$GITHUP_PATH`, a sibling `../GitHup` checkout, or
a fresh clone in `.dev/GitHup`.

## Hosting

GitHub Pages, deployed by Actions (**Settings → Pages → Source: GitHub Actions**), with the custom
domain `status.stux.games` set in the Pages settings. DNS: a `CNAME` record for `status` pointing
at `stuxgames.github.io`. The repository is public, so the page's live refresh can read
`data/summary.json` straight from GitHub.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Versioning

This project uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

Releases are made on the `test` branch, go to `staging` through a pull request, and go live when the pull request from `staging` into `main` is merged; see [CONTRIBUTING.md](CONTRIBUTING.md#branches-and-going-live).

## License

&copy; 2026 Stux.Group. All rights reserved. This repository is not licensed for reuse or
redistribution, see [LICENSE](LICENSE).

---

*Built & Maintained by <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.games/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.games/icon-dark.png"><img src="https://global.media.stux.games/icon-dark.png" height="14" alt="Stux.Games" valign="middle"></picture> [Stux.Games](https://github.com/StuxGames), Hosted by <img src="https://github.com/Stuxedo.png" height="14" alt="Stuxedo" valign="middle"> [Stuxedo](https://stuxedo.com), powered by [GitHup](https://githup.stux.group).
Stux.Games is a part of the <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/icon-dark.png"><img src="https://global.media.stux.group/icon-dark.png" height="14" alt="Stux.Group" valign="middle"></picture> Stux.Group brand of businesses.*
