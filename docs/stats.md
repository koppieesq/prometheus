# Resource usage with Beszel

`prm stats` runs [Beszel](https://beszel.dev) (MIT) on the host, on a hostname of your choosing. It charts CPU,
memory, disk, disk I/O, network and temperatures for the host, and CPU, memory and network **for every container**,
with history and alerts. Uptime Kuma (`prm monitor`) answers "is it up?"; Beszel answers "what is it using?". They
are independent; run either or both.

There is nothing to set up per container or per site. The agent lists every container through the Docker API on
each pass, so a site created later shows up on its own, as `<site>-web-1`, `<site>-php-1` and so on.

## Set it up

Point a hostname's DNS at the host (an `A` record for `stats.example.com`, say), then:

```sh
cp stats/.env.example stats/.env && $EDITOR stats/.env    # STATS_DOMAIN=stats.example.com
bin/prm stats up
```

`up` does the whole setup:

1. generates an admin account into `stats/.env` (`STATS_ADMIN_EMAIL`, default `admin@<STATS_DOMAIN>`, and a random
   `STATS_ADMIN_PASSWORD`; set either yourself first if you like). The hub creates that account on its first start,
   so, unlike a fresh Kuma, there is no window in which a stranger can claim the dashboard;
2. starts the hub, writes `edge/sites/_stats.caddy` and reloads the edge. Caddy gets the certificate on the first
   request;
3. logs in to the hub as that admin and writes its public key and a registration token into `stats/.env`
   (`STATS_KEY`, `STATS_TOKEN`);
4. starts this host's agent, which registers itself with the hub under the host's hostname.

Open `https://<STATS_DOMAIN>/`, log in with the email and password from `stats/.env`, and the host is there within a
minute. Click it for the charts; the containers are in the table below them. `stats/.env` is left readable only by its
owner (mode 600): it holds the admin password and the token.

Running `up` again is safe: it changes nothing that is already set up.

## Alerts

Under **Settings > Notifications** add where alerts go (email, ntfy, Discord, Slack, Telegram, anything
[Shoutrrr](https://containrrr.dev/shoutrrr/) supports). Then, on the host's row, the bell sets thresholds: CPU,
memory, disk, bandwidth, temperature, and whether the host is down.

## More hosts

Every other host reports to the same dashboard. On the hub's host:

```sh
bin/prm stats join
```

prints three lines (`STATS_HUB_URL`, `STATS_KEY`, `STATS_TOKEN`). On another host running prm, put them in its
`stats/.env` and run `bin/prm stats up` there: it starts only an agent, no hub, and the agent connects out to
`https://<STATS_DOMAIN>` through the edge. `join` also prints a `docker run` line for a host without prm.

The token lets any machine add itself to the dashboard: treat it like a password. To revoke it, turn the universal
token off under **Settings > Tokens & Fingerprints**; hosts already connected stay connected, each bound to its own
machine's fingerprint.

## How it fits together

- **hub** (`henrygd/beszel`, alias `prm-stats` on the `edge` network): the dashboard and the history, in the
  `prm-stats_hub_data` volume. The edge serves it on `STATS_DOMAIN`. Agents connect to it over a WebSocket; it never
  dials out to them (`DISABLE_SSH`).
- **agent** (`henrygd/beszel-agent`): shares the host's network namespace, which it needs to see the host's network
  interfaces. It listens on nothing (`DISABLE_SSH`) and reaches the hub at `127.0.0.1:8090`.
- **docker-api** (`tecnativa/docker-socket-proxy`): the agent never gets the Docker socket, because whoever holds
  the socket controls the host. The proxy answers read-only queries about containers, images and the engine, and
  refuses anything else: no starting, stopping, exec'ing, or reading volumes, networks or secrets.

The hub and the proxy each publish a **loopback-only** port (`127.0.0.1:8090`, `127.0.0.1:2377`) for the agent,
since the agent is on the host's network rather than a Docker one. Loopback is unreachable from outside the host
and from containers on bridge networks, which is every site. Change them with `STATS_PORT` and
`STATS_DOCKER_PORT` if something else already uses them.

Container **logs and inspect output** (which includes each container's environment) can be viewed in the
dashboard by anyone who can log in. Set `STATS_CONTAINER_DETAILS=false` in `stats/.env` and `prm stats up` to turn
that off.

## Operations

```sh
bin/prm stats logs --tail 50
bin/prm stats ps
bin/prm stats down          # stops it and removes the route; history and accounts stay in the hub_data volume
bin/prm stats up            # back, as it was
```

`prm update` pulls the hub's, agent's and proxy's images with everything else, and recreates them if they were
running. Back up the `prm-stats_hub_data` volume, or accept losing the history.

If you delete `prm-stats_hub_data`, the hub makes a new key: remove `STATS_KEY` and `STATS_TOKEN` from
`stats/.env`, run `prm stats up`, and run `join` again for the other hosts. Changing the admin's password in the
dashboard is fine; put the new one in `STATS_ADMIN_PASSWORD` only if `up` has to read the key again.

The hub is limited to 256 MB (`STATS_MEM_LIMIT`), the agent and the proxy to 64 MB each; Beszel itself shows what
they actually use, in the container table.

## What it can't tell you

Like Kuma, a dashboard on the host can't report that the host itself is down. Set `STATS_HEARTBEAT_URL` in
`stats/.env` to a dead man's switch (a free healthchecks.io check, say) and run `prm stats up`: the hub pings it every
minute, so silence raises an alarm somewhere else.
