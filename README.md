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
| `loki`, `prometheus`, `grafana` | pending |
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
  only needs a route in `traefik/routes.yml`. Names that must point elsewhere go in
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
Routes live in `routes.yml`; restart the stack after changing them. Check with
`curl -fsS http://127.0.0.1:8082/ping` and, for a route,
`curl -H 'Host: <name>.home' http://127.0.0.1/`. Traefik refuses an empty
routes file, so start it together with at least one routed stack.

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
