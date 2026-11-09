# Disaster recovery / replication

How to rebuild the `edge-proxy` LXC (public TLS reverse proxy for
`compagnie-lily.org`) from this repo on a bare Debian 12 host.

Target end state: Caddy v2 serving the 12 `homeN.compagnie-lily.org` sites in
`caddy/Caddyfile`, plus the cron-driven DNS updater keeping the public A records
pointed at the current home WAN IP, and (optionally) the Happy daemon that links
this CT to the Happy phone app. See `CLAUDE.md` for the full operational
picture and the *why* behind each piece.

## Prerequisites

- Debian 12 LXC on the `192.168.45.0/24` LAN, reachable at `192.168.45.37`
  (upstreams are addressed by LAN IP, so the address matters).
- Home-router port-forwards **80 and 443 → 192.168.45.37**.
- The `homeN` A records must already exist in the o2switch zone (the updater
  only *refreshes* existing records — see `CLAUDE.md` → "Public DNS state").
- cPanel API token for the o2switch account (for the DNS updater).

## 1. Install Caddy (Cloudsmith stable apt repo)

```bash
apt-get install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | gpg --dearmor -o /usr/share/keyrings/caddy-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | tee /etc/apt/sources.list.d/caddy-stable.list
apt-get update && apt-get install -y caddy
```

This creates the `caddy` user/group and installs the stock systemd unit
(`caddy/caddy.service` here is an unmodified snapshot for reference/diff — you
do **not** normally copy it). If `apt-get update` later fails with
`EXPKEYSIG ABA1F9B8875A6661`, re-fetch the gpg.key (same command above) — the
Cloudsmith signing key rotates.

## 2. Drop in the Caddyfile

```bash
install -d -o caddy -g caddy /var/log/caddy       # log dir, owned by caddy
cp caddy/Caddyfile /etc/caddy/Caddyfile

# Validate as the caddy user — validating as root pre-creates the per-site
# log files root:root 0600 and the daemon then can't open them (see CLAUDE.md).
sudo -u caddy caddy validate --config /etc/caddy/Caddyfile
systemctl enable --now caddy
systemctl status caddy --no-pager
```

Caddy will now request certs for all 12 sites via ACME (Let's Encrypt →
ZeroSSL fallback). This only succeeds once DNS + port-forwards are correct.

## 3. Install the DNS updater

```bash
cp .cpanel-api.env.example .cpanel-api.env && chmod 600 .cpanel-api.env
$EDITOR .cpanel-api.env                          # fill in host/user/token

bash cpanel-api.sh Variables/get_user_information | jq .status   # auth check
bash update-77d-records.sh                       # dry run
bash update-77d-records.sh --apply               # real run

# Install the cron entry (every 5 min):
crontab -l 2>/dev/null | grep -qF update-77d-records.sh || \
  (crontab -l 2>/dev/null; grep -v '^#' crontab.root) | crontab -
```

Log: `/var/log/77d-updater.log`.

## 3b. Enable the Caddyfile sync hook (optional but recommended)

```bash
git config core.hooksPath hooks
```

`hooks/pre-commit` then re-syncs `caddy/Caddyfile` from the live
`/etc/caddy/Caddyfile` on every commit, so the snapshot can't drift. It's a
no-op on any host where the live file is absent. (Git doesn't enable committed
hooks automatically — this one line per clone is required.)

## 3c. Happy daemon (optional — drive Claude Code sessions from the phone)

Links this CT to the Happy app via the self-hosted relay at
`https://home8.compagnie-lily.org` (happy-server on CT 111). Needs Claude Code
installed and logged in as root.

`happy` 1.2.6 needs **Node ≥ 20** (Debian 12's Node 18 crashes on startup with
`SyntaxError: Invalid regular expression flags`) and about **1.8 GB** of disk,
plus ~0.8 GB of npm cache during the install. Don't try it on a 5 GB rootfs; that
filled the disk on 2026-11-09 and Caddy stopped writing access logs until space was freed.

```bash
# Node 22 LTS from NodeSource (replaces Debian's nodejs; nothing else here uses it)
install -d -m 755 /etc/apt/keyrings
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key \
  | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_22.x nodistro main" \
  > /etc/apt/sources.list.d/nodesource.list
apt-get update && apt-get install -y nodejs

npm config set prefix /usr/local --location=global   # so the binary is /usr/local/bin/happy
npm i -g happy && npm cache clean --force
echo 'export HAPPY_SERVER_URL=https://home8.compagnie-lily.org' >> ~/.bashrc

# Interactive, in a real terminal: choose "Mobile App" and scan the QR with the phone
HAPPY_SERVER_URL=https://home8.compagnie-lily.org happy auth login --force
chmod 600 ~/.happy/access.key        # login creates the machine credential world-readable

# systemd: daemon + 5-min watchdog
install -m 644 happy/happy.service happy/happy-health.service happy/happy-health.timer /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now happy.service happy-health.timer
HAPPY_SERVER_URL=https://home8.compagnie-lily.org happy daemon status   # want "Daemon is running"
```

`systemctl status happy` is **not** a liveness check: `happy daemon start` forks
and exits 0, so the unit stays `active (exited)` even after the daemon dies.
`happy-health.timer` runs `happy daemon status` every 5 min and restarts the unit
if the daemon is down. Logs in `~/.happy/logs` contain live bearer tokens, so never paste them.

## 4. Verify

```bash
systemctl status caddy --no-pager
curl -sS http://127.0.0.1:2019/config/apps/http/servers/srv0/routes | jq '.[].match[].host'
for h in home home2 home3 home4 home6 home7 home8 home9 home10 home11 home12; do
  curl -sS -o /dev/null -w "%{http_code} $h\n" https://$h.compagnie-lily.org/healthz
done
crontab -l | grep update-77d

# If §3c was done:
HAPPY_SERVER_URL=https://home8.compagnie-lily.org happy daemon status        # "Daemon is running"
ps -o cgroup= -p "$(pgrep -f 'happy/dist.*daemon' | head -1)"              # /system.slice/happy.service
systemctl list-timers happy-health.timer --no-pager
```

Then in the Happy app, start a New Session on this machine in `/root/caddy-manager` and check that it answers.

## What this repo does NOT restore

- **The upstream services themselves** — Matrix/Synapse (`home6`), the apps on
  `192.168.45.20`, etc. This host is only the edge proxy; restoring it makes the
  proxy healthy but each backend must be brought up separately.
- **Issued certificates** — not backed up. Caddy re-requests them on first run;
  no action needed as long as DNS + ports are correct (mind Let's Encrypt rate
  limits if you rebuild repeatedly — the ZeroSSL fallback covers overflow).
- **`.cpanel-api.env`** — secret, git-ignored. Recreate from the example.
- **Happy machine identity (`~/.happy/`)** — not backed up. Re-run `happy auth login`.
  The rebuilt CT shows up in the app as a new machine, so remove the stale one there.
- **Claude Code login** — log in again before starting the Happy daemon.
