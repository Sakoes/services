# Homelab services

Independent Compose projects, run manually with rootful Podman. The sibling
[homelab flake](../homelab) owns Podman, the firewall, per-stack state
directories and native node-exporter/Alloy, and starts the stacks listed in its
`homelab.composeAutostart` at boot (`compose-<stack>.service`); the rest stay manual.

## Rebuild status

The stacks are being rebuilt one at a time. Do **not** start a stack that is not
marked rebuilt: its mounts, image pins and docs are leftovers from experiments.

| Stack | Status |
|---|---|
| `traefik` | rebuilt |
| `homepage` | rebuilt |
| `pihole` | rebuilt (runs on the Pi only) |
| `loki`, `prometheus`, `grafana` | rebuilt |
| `home-assistant` | pending |
| `stremio` | pending |
| `nodeodm`, `webodm` | pending |

## Conventions

- **State:** `/srv/services/<stack>/` on homelab (ZFS `tank/services`). Nix creates
  the directories with their exact owners/modes; Compose only bind-mounts them.
  Never point a mount at the checkout or at a missing path.
- **Secrets:** `/srv/services/<stack>/secrets.env`, root:root 0600, created by hand,
  never committed. Pass it with `--env-file`; stacks without secrets use
  `--env-file /dev/null` so no checkout dotenv is loaded.
- **Network:** apps listen on `127.0.0.1` (or host network bound to loopback) and are
  reached through Traefik at `<name>.home`. Only Pi-hole (53) and Traefik (80) face
  the LAN. Pi-hole resolves every `*.home` name to Traefik on homelab, so a new app
  only needs a route in `traefik/dynamic/routes.yml`. Names that must point elsewhere go in
  `pihole/custom.list`.
- **Images:** fully qualified and pinned to a version tag.
- **Hardening:** every container gets `cap_drop: [ALL]` plus only the capabilities
  it needs (comment why), and `security_opt: [no-new-privileges]` unless the image
  relies on file capabilities. Run as a non-root UID: the image's own, or one from
  the 2000–2099 range allocated in the homelab `stacks` table, via `user:` or the
  image's own PUID-style switch. Never UID 1000, which is `isaac` on the host.
- **Logs:** every container logs to journald with tag `compose-<project>.service`;
  Alloy turns that into Loki's `unit` label, no Alloy change needed:

  ```yaml
  logging:
    driver: journald
    options:
      tag: compose-<project>.service
  ```

## Stacks

### traefik

Host network, `:80` (LAN-facing, opened by the homelab firewall) and a loopback
ping endpoint on `127.0.0.1:8082`. No state, no secrets (`--env-file /dev/null`).
Routes live in `dynamic/routes.yml`; the whole directory is mounted and watched, so
edits apply live (check `journalctl CONTAINER_TAG=compose-traefik.service` for
parse errors; a broken file keeps the last good routes and fires the "Traefik logged
errors" alert). Only `traefik.yml` or `compose.yaml` changes need a restart.
Prometheus metrics are served on the ping entrypoint at `/metrics` and shown on the
Grafana "Homelab Traefik" dashboard. Check
with `curl -fsS http://127.0.0.1:8082/ping` and, for a route,
`curl -H 'Host: <name>.home' http://127.0.0.1/`.

### homepage

`homelab.home` → `127.0.0.1:3001`. No secrets (`--env-file /dev/null`).
State: `/srv/services/homepage/config` (UID 2001, skeleton files Homepage generates);
the YAML in `homepage/config/` is mounted read-only over it. Add a
`services.yaml` entry when a stack is rebuilt.

### pihole

Runs on the Pi only (`192.168.50.248`), the LAN's DNS (TCP/UDP 53). There is no
Traefik on the Pi, so the Pi serves the admin UI at `pihole.home` itself on
`PIHOLE_WEB_BIND`. State: `/srv/services/pihole/etc-pihole`, a symlink into
`/var/lib/pihole` on the Pi (UID 2002; FTL runs as `PIHOLE_UID` and the image chowns
its files to it). Every `*.home` name resolves to Traefik on homelab
(`192.168.50.223`) via an `address=` wildcard; `custom.list` holds the exceptions,
which win over it. Restart the stack
after editing it. Settings passed as `FTLCONF_*` are read-only in the web UI.

`/srv/services/pihole/secrets.env` (root:root 0600):

```dotenv
WEBPASSWORD=<admin password>
PIHOLE_DNS_BIND=192.168.50.248
PIHOLE_WEB_BIND=192.168.50.248:80
```

The DNS bind has no default so the stack stays host-agnostic. Test with
`dig @192.168.50.248 homelab.home` and a public name before pointing the router's
DHCP DNS at it.

Blocklists and the allowlist live in Pi-hole's `gravity.db`, not in this repo, so
record every change here. Adblock-format URLs (Pi-hole v6 blocks subdomains too):

| List | URL | State |
|---|---|---|
| Hagezi Multi Pro (ads, tracking, telemetry) | `https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt` | enabled |
| Hagezi TIF, full (malware, phishing) | `https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/tif.txt` | enabled |
| StevenBlack hosts | `https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts` | disabled, superseded by Pro |

Exact allowlist entries (each is blocked by Pro):

| Domain | Why |
|---|---|
| `inventory.mtech.supercell.com` | Clash Royale shop and offers |
| `androidtvwatsonfe-pa.googleapis.com` | Google TV home screen rows |
| `androidtvchannels-pa.googleapis.com` | Google TV home screen channels |

Avoid stacking aggressive lists or vendor "native tracker" lists: earlier extra
lists broke casting and Clash Royale. When something breaks, filter the query log
on that device's IP, find the blocked domain and allowlist it here and in Pi-hole
(`pihole allow <domain> --comment "<reason>"`; comments reject `;` and `/`).
After changing lists, run `pihole -g` in the container.

### loki

Host network, every listener on loopback (`127.0.0.1:3100` HTTP, `:9096` gRPC),
no authentication, so never route it through Traefik. Native Alloy pushes the
journal to it. No secrets (`--env-file /dev/null`). State:
`/srv/services/loki/data` (UID 2003): chunks, TSDB index, WAL, compactor;
72h retention. Check with `curl -fsS http://127.0.0.1:3100/ready`.

### prometheus

Host network, `127.0.0.1:9090`, not routed through Traefik. Scrapes itself,
Loki and the native Alloy (`:12345`) and node-exporter (`:9100`). No secrets
(`--env-file /dev/null`). State: `/srv/services/prometheus/data` (UID 2004);
7d / 20GB retention, whichever comes first. Check with
`curl -fsS http://127.0.0.1:9090/-/ready` and `/api/v1/targets`.

### grafana

`grafana.home` → `127.0.0.1:3002` (host network, to reach Prometheus and Loki on
loopback). Datasources, the Infrastructure dashboards and alert rules are
provisioned read-only from this checkout; alerts evaluate but have no
notification channel. State: `/srv/services/grafana/data` (UID 2005, SQLite DB
and plugins). Check with `curl -fsS http://127.0.0.1:3002/api/health`.

`/srv/services/grafana/secrets.env` (root:root 0600):

```dotenv
GF_SECURITY_ADMIN_USER=<admin user>
GF_SECURITY_ADMIN_PASSWORD=<admin password>
GF_SECURITY_SECRET_KEY=<stable random key, e.g. openssl rand -hex 32>
```

The admin credentials only seed a new database; change the password in the UI
afterwards. Never rotate the secret key: it encrypts stored datasource secrets.

## Running a stack

From the stack directory, always with `-p <stack>`:

```sh
findmnt -M /srv/services        # state dataset must be mounted
sudo podman compose --env-file /dev/null -f compose.yaml -p homepage config -q
sudo podman compose --env-file /dev/null -f compose.yaml -p homepage up -d
sudo podman compose --env-file /dev/null -f compose.yaml -p homepage logs -f
sudo podman compose --env-file /dev/null -f compose.yaml -p homepage stop
```

`stop` keeps containers; `down` removes containers/network but not bind data.
Never use `down -v` or prune as routine recovery. Never print rendered `config`
for secret-bearing stacks.
