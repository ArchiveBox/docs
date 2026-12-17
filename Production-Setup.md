# Production Setup

[Download docker-compose.yml](https://raw.githubusercontent.com/ArchiveBox/docker-archivebox/main/production/docker-compose.yml) to run ArchiveBox with public HTTPS and isolated snapshot replay through Cloudflare Tunnel.

## docker-compose

Create a deployment directory on your Linux Docker host.

```bash
mkdir -p ~/archivebox-cloudflare/etc/cloudflared
cd ~/archivebox-cloudflare
```

Download the file and replace `example.org` with a dedicated domain in your
Cloudflare account. Starting the tunnel replaces any existing wildcard DNS
record for that domain.

```bash
curl -fsSL https://raw.githubusercontent.com/ArchiveBox/docker-archivebox/main/production/docker-compose.yml -o docker-compose.yml
```

[Get a Cloudflare certificate](https://dash.cloudflare.com/argotunnel) for
your domain and save it as `./etc/cloudflared/cert.pem`. Give `cloudflared`
access to the certificate and a private directory for its tunnel credentials.

```bash
sudo chown 65532:65532 ./etc/cloudflared ./etc/cloudflared/cert.pem
sudo chmod 700 ./etc/cloudflared
sudo chmod 600 ./etc/cloudflared/cert.pem
```

The default configuration stores the collection in `./data` and makes captures
public. **For a private collection**, set `PERMISSIONS: private` and
`PUBLIC_INDEX: "False"` before starting ArchiveBox. For remote storage,
configure [rclone](#rclone) before the first capture.

```yaml
services:
    archivebox:
        image: archivebox/archivebox:dev
        restart: unless-stopped
        stop_grace_period: 40s
        shm_size: 1gb
        ulimits:
            nofile:
                soft: 8192  # concurrent replay files, SQLite connections, and capture hooks
                hard: 524288
        labels:
            com.centurylinklabs.watchtower.scope: "${COMPOSE_PROJECT_NAME}"
        volumes:
            - ./data:/data
            # Optional rclone storage. Enable the volumes block below too.
            # - archive:/data/archive
        environment:
            BASE_URL: https://example.org
            SERVER_SECURITY_MODE: safe-subdomains-fullreplay
            PERMISSIONS: public
            PUBLIC_ADD_VIEW: "False"

    # Opt in with COMPOSE_PROFILES=watchtower in .env. The socket grants control of Docker.
    watchtower:
        profiles: [watchtower]
        image: nickfedor/watchtower:1.23.2
        restart: unless-stopped
        # Limit updates to this project's ArchiveBox server, including on shared hosts.
        command: --scope ${COMPOSE_PROJECT_NAME} --cleanup --interval 120 --stop-timeout 40s
        labels:
            com.centurylinklabs.watchtower.scope: "${COMPOSE_PROJECT_NAME}"
            com.centurylinklabs.watchtower.enable: "false"
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock

    argo:
        image: cloudflare/cloudflared
        # Keep cloudflared from using its log format as the tunnel export format.
        command: >-
            tunnel --output= --no-autoupdate --loglevel info --retries 15 --protocol http2
            --overwrite-dns --hostname *.example.org --url http://archivebox:5797
            --name archivebox.example.org
        volumes:
            - ./etc/cloudflared:/etc/cloudflared
        cpus: 4
        mem_limit: 2048m
        restart: always

    archivebox-chat-bot:
        profiles: [chatbot, chatbot-public]
        image: archivebox/archivebox-chat-bot:latest
        restart: unless-stopped
        # Set the console password locally before publishing a webhook endpoint.
        ports:
            - "127.0.0.1:5798:5798"
        volumes:
            - ./archivebox-chat-bot:/data

    argo-chatbot:
        profiles: [chatbot-public]
        image: cloudflare/cloudflared
        depends_on:
            archivebox-chat-bot:
                condition: service_healthy
        command: >-
            tunnel --output= --no-autoupdate --loglevel info --retries 15 --protocol http2
            --overwrite-dns --hostname chatbot.example.org --url http://archivebox-chat-bot:5798
            --name chatbot.example.org
        volumes:
            - ./etc/cloudflared:/etc/cloudflared
        restart: always

# Optional rclone storage for captures. Keep SQLite and browser profiles local.
# volumes:
#     archive:
#         driver: rclone
#         driver_opts:
#             remote: "archivebox-s3:data/archive"
#             allow_other: "true"
#             dir_cache_time: 10m
#             vfs_cache_mode: full
#             # Leave space for SQLite and Docker when the cache shares their disk.
#             vfs_cache_max_size: 32G
#             vfs_cache_min_free_space: 20G
#             vfs_cache_max_age: 168h
#             vfs_read_chunk_size: 8M
#             vfs_read_chunk_size_limit: 64M
#             vfs_links: "true"
#             uid: "911"
#             gid: "911"
```

## Start and verify

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 argo
```

Open `https://admin.example.org/admin/` to complete setup and create your admin.
Check `https://web.example.org`, sign in on the admin hostname, and open a saved
capture. Confirm its raw HTML loads from a `snap-…` hostname with valid HTTPS.

ArchiveBox supports multiple servers for one collection. Each server runs
the web UI, admin, REST API, and crawler. Servers run separate crawls in
parallel. Once a server claims a crawl, it keeps all its URLs through retries,
pauses, and local runner restarts. Another server can resume unfinished work
when the owner's claim expires. Run `archivebox add` inside the server
container to capture locally, or use `archivebox add --bg` to let any server
claim the new crawl.

| Deployment | What to share |
| --- | --- |
| Two or more containers on one Docker host with SQLite | Mount the same local Docker volume at `/data` in every container. This shares `index.sqlite3`, `ArchiveBox.conf`, and captures. Keep SQLite on a local filesystem with working file locks. Never put it on NFS, SMB, or an object storage mount. |
| Multiple hosts with PostgreSQL and Backblaze B2 or S3 | Give each server its own local `/data`. Set `ARCHIVEBOX_DATABASE_ENGINE=postgresql` and point `ARCHIVEBOX_DATABASE_HOST`, `ARCHIVEBOX_DATABASE_PORT`, `ARCHIVEBOX_DATABASE_NAME`, `ARCHIVEBOX_DATABASE_USER`, and `ARCHIVEBOX_DATABASE_PASSWORD` at the same database. Mount the same bucket prefix at `/data/archive` on each host using [rclone](#rclone). |

When servers start together, `archivebox init` serializes migrations using a
PostgreSQL advisory lock or a local file lock on SQLite. Use a direct
PostgreSQL connection or session pooling during migrations. To move from
SQLite to PostgreSQL, migrate the existing data separately. Changing the
database settings alone leaves the collection in SQLite.

Run the same ArchiveBox version with [multi-server support](https://github.com/ArchiveBox/ArchiveBox/commit/8edac3a2431a23c59a55cca1bca239725d6beff3)
on every server. Give each service a distinct, stable
`ARCHIVEBOX_MACHINE_ID` such as `lime` or `lemon`, including for CLI commands
run in that service. On SQLite, setting this on every container enables
coordination between runners. Keep temporary directories local to each node.

Use the same `BASE_URL`, `SECRET_KEY`, permissions, and capture defaults on
every server. Each machine has its own configuration in the database.
Changes to one machine do not automatically update the others. With separate
rclone mounts, give each host its own cache. Set `vfs_write_back: 0s` to start
uploads when files close. Use `dir_cache_time: 10m` (`--dir-cache-time=10m`
on a host mount) so capture and indexing tools can reuse directory listings
without repeated requests to the bucket. Other hosts may see an older listing
for up to ten minutes after a change.

Route the public hostnames, including `snap-…`, through a load balancer
that preserves the original `Host` header. For Cloudflare Tunnel, run a
connector on each public server with the same tunnel ID and point it at
the local ArchiveBox service. Check the `X-ArchiveBox-Node` response header
in your browser's Network panel to identify the server that handled a
request. Verify that you can sign in through
one server and open the admin on another. Submit two separate crawls and
check that both servers can replay the results.

To save links from chats, enable [ArchiveBox Chat Bot](#notifications-and-private-access)
in the same Compose file. These related projects have their own deployments.

| Service | When to use it |
| --- | --- |
| [ArchiveBox Hub](https://github.com/ArchiveBox/archivebox-hub#initial-setup) | Share services such as TLSNotary, favicons, AI inference, and Sonic across multiple ArchiveBox servers. Deploy Hub once for the fleet. |
| [ArchiveBox Proxy](https://github.com/ArchiveBox/archivebox-proxy#installation) | Capture pages as you browse, cache downloads, and replay archived responses. Use the [Proxy Compose file](https://github.com/ArchiveBox/archivebox-proxy/blob/main/docker-compose.yml) for a server with recording enabled, or run the [Proxy plugin on Hub](https://github.com/ArchiveBox/abx-plugins/tree/main/abx_plugins/plugins/proxy/hub). |
| [Gatus](https://github.com/ArchiveBox/docker-archivebox/tree/main/status) | Monitor availability and response times for the web UI, admin, API, and other public services. |

If SQLite lives on compressed ZFS and switching folders is slow, check
`cache_target_bytes` in `/proc/spl/kstat/zfs/dbufstats` on the host. On one
server with a 3 GiB ARC limit and 128 KiB ZFS records, changing
[`dbuf_cache_shift`](https://openzfs.github.io/openzfs-docs/man/v2.2/4/zfs.4.html#dbuf_cache_shift)
from `5` to `3` let ZFS keep more decompressed blocks available for reuse.
Across eight smart folders, median time to load the ArchiveResults for 50 rows
fell from about 500 ms to 80–110 ms on repeat visits.

This host-wide setting raises the dbuf target from 1/32 to 1/8 of the current
ARC target, leaving less room for other cached data. It keeps the ARC limit
unchanged. Record the original value and compare the same folders under
similar capture load before keeping the change.

```bash
cat /sys/module/zfs/parameters/dbuf_cache_shift
echo 3 | sudo tee /sys/module/zfs/parameters/dbuf_cache_shift
```

On Linux hosts where ZFS loads before `systemd-tmpfiles-setup.service`,
add this line to `/etc/tmpfiles.d/archivebox-zfs.conf` to apply it at boot.

```text
w /sys/module/zfs/parameters/dbuf_cache_shift - - - - 3
```

To roll back, remove that line and repeat the `tee` command with the original value.

## Domain and DNS

| Hostname | Purpose |
| --- | --- |
| `admin.example.org` | Setup, login, and administration |
| `web.example.org` | Public web UI |
| `api.example.org` | API |
| `snap-<id>.example.org` | Isolated JavaScript replay for one snapshot |

Check that your edge certificate covers `*.example.org`. If you choose
`BASE_URL=https://archive.example.org`, you need coverage for
`*.archive.example.org`. See [Cloudflare certificate coverage](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/)
and follow the setup wizard’s DNS and TLS checks.

## rclone

Mount only `/data/archive` remotely. Keep SQLite, browser profiles, logs,
and the Sonic index on local storage. For S3, B2, or R2,
[install the rclone Docker volume plugin](Setting-Up-Storage#option-b-running-rclone-with-the-docker-storage-plugin)
and configure your remote before the first start. Uncomment `- archive:/data/archive`
and the bottom `volumes` block in `docker-compose.yml`. Set `remote` to your
archive path and match `uid` and `gid` to the owner of `./data`.

For an existing collection, stop writers and [copy and verify the captures](Setting-Up-Storage#rclone)
before enabling the volume. Use `--links` with `rclone copy` and `rclone check`,
and `vfs_links` on the mount to preserve snapshot symlinks. Keep the original
files until capture and replay work after a restart. Mounting the volume hides
the local contents of `./data/archive`.

If you already [mount storage on the host](Setting-Up-Storage#option-a-running-rclone-on-a-bare-metal-host),
bind the mounted directory to `/data/archive` instead. Start ArchiveBox only
after the mount is ready. If the mount fails, stop ArchiveBox, restore and
verify the mount, then recreate the container.

Update rclone separately from ArchiveBox. Before a [Docker plugin upgrade](https://docs.docker.com/reference/cli/docker/plugin/upgrade/),
stop writers, let pending uploads finish, and stop all containers using the
volume. Preserve the rclone configuration and VFS cache.

For large S3 or Backblaze B2 mounts, [ArchiveBox’s patched rclone](https://github.com/ArchiveBox/rclone#readme)
can look up a snapshot without listing every sibling directory.

## Cloudflare

### Zone settings that must stay off

Disable these features for the zone to preserve the original content of
archived pages during replay.

| Setting | Why it must be off |
|---|---|
| Email Address Obfuscation (`email_obfuscation`) | Rewrites email addresses inside archived pages into `/cdn-cgi/l/email-protection` links. |
| Server-side Excludes (`server_side_exclude`) | Strips marked content from archived HTML. |
| Automatic HTTPS Rewrites (`automatic_https_rewrites`) | Rewrites `http://` links inside archived HTML. |
| Replace insecure JavaScript libraries (`replace_insecure_js`) | Rewrites `<script>` URLs inside archived HTML. |
| Speed Brain (`speed_brain`) | Adds a `Speculation-Rules` header that makes browsers prefetch links from archive and admin pages. |
| Rocket Loader, Mirage, Polish, Auto Minify | Rewrite scripts, images, or markup. |
| Web Analytics automatic setup (RUM `auto_install`) | Injects a `cloudflareinsights` beacon script into every page; the snapshot CSP blocks it, so it only adds errors. |

### Argo Smart Routing

Argo Smart Routing can reduce latency for uncached requests when Cloudflare
routes traffic through a distant location.

## Notifications and private access

[ArchiveBox Chat Bot](https://github.com/ArchiveBox/archivebox-chat-bot#connect-your-chat-apps)
saves links from Slack, Discord, Telegram, and other chats. Start it locally
to set the console password before making it public.

```bash
docker compose --profile chatbot up -d
```

Open the [Chatbot Admin Console](http://127.0.0.1:5798/) on the Docker host.
For a remote host, run `ssh -L 5798:127.0.0.1:5798 user@your-server` first.
Set the ArchiveBox server URL to `http://archivebox:5797`, enter your
ArchiveBox API key, and choose a chat provider.

If the provider needs a public webhook, start the bot’s own tunnel.
This sets the DNS record for `chatbot.example.org`.

```bash
docker compose --profile chatbot-public up -d
```

If you use Cloudflare Access, authorize unattended clients with a Service Auth
policy and service token. Keep the service token separate from `cert.pem`.
See the [Changedetection guide](Change-Detection#cloudflare-choose-the-shortest-connection)
for notification headers and tests.
