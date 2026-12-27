# Yet another Pi-hole list

> Actually this project is not 'yet another'. I tried to improve what other projects missed. Also added an auto updater.

 [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0) [![Twitter Follow](https://img.shields.io/twitter/follow/javanrasokat.svg?style=social&label=Follow)](https://twitter.com/intent/follow?screen_name=javanrasokat)

**Supports Pi-hole 5 and above.**

## Prerequisites

Run the updater on your Pi-hole host as **root** (for example with `sudo`).

| Requirement | Notes |
|-------------|--------|
| [Pi-hole](https://pi-hole.net/) 5+ | Must provide the `pihole` command. |
| `sqlite3` | SQLite **CLI** used to import URLs into `gravity.db`. Pi-hole may install `php-sqlite3` for PHP only; that is **not** enough. On Debian/Ubuntu/Raspberry Pi OS: `sudo apt install sqlite3` |
| `curl` | Downloads `adlists.list.updater`. |
| `grep` | Skips comment lines in the list file. |

Optional, only when you pass `1` to update the OS and Pi-hole before refreshing lists:

| Requirement | Notes |
|-------------|--------|
| `apt-get` | Debian/Ubuntu/Raspberry Pi OS package updates. |

## Quickstart

```bash
cd ~
git clone --depth=1 https://github.com/JavanXD/ya-pihole-list.git ya-pihole-list
cd ya-pihole-list
sudo chmod a+x adlists-updater.sh
sudo ./adlists-updater.sh
```

The default list URLs live in [`adlists.list.updater`](adlists.list.updater). The script downloads the latest published copy from this repository, merges it into Pi-hole's gravity database, and runs `pihole updateGravity`.

## How to append your own adlists

1. Fork this project.
2. Add blocklist URLs to `adlists.list.updater` (one URL per line; `#` starts a comment).
3. Point `adListSource` in `adlists-updater.sh` at your fork's raw `adlists.list.updater` URL, or maintain the file locally on the Pi-hole host.

## Enabling Raspbian and Pi-hole auto updater

Pass `1` to also run `apt-get dist-upgrade` and `pihole updatePihole` before refreshing lists:

```bash
sudo ./adlists-updater.sh 1
```

## Updating your adlists automatically

> Pi-hole does not refresh subscribed adlist URLs on its own. This updater downloads the current list set and imports it into `gravity.db`, which matters for blocking newly reported phishing and malware domains.

1. Create a scheduled task:

   ```bash
   sudo crontab -e
   ```

2. Example: run every 12 hours (adjust the schedule and path as needed):

   ```bash
   0 */12 * * * /home/pi/ya-pihole-list/adlists-updater.sh 1 >/dev/null
   ```

## Screenshots

<img width="900" alt="grafik" src="https://user-images.githubusercontent.com/4342160/115691780-a5de6180-a35e-11eb-99d9-256b86d7b921.png">

<img width="900" alt="grafik" src="https://user-images.githubusercontent.com/4342160/115691582-7d566780-a35e-11eb-93e2-59c9c5fcbd65.png">

## Other

### Helpful links

* https://filterlists.com/ - A great search engine to find suitable blocklists.
* https://firebog.net/ - A collection of good blocklists.

### License

Each converted / modified list file is licensed under the same license as the original list.

### Disclaimer

This project is in no way affiliated with the core Pi-Hole project or organization. This project was created as a contribution to the community. Use at your own risk.