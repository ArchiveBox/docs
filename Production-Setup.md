# Production Setup

[Download docker-compose.yml](https://raw.githubusercontent.com/ArchiveBox/docker-archivebox/main/production/docker-compose.yml) to run ArchiveBox with public HTTPS and isolated snapshot replay through Cloudflare Tunnel.

## docker-compose

On your Linux Docker host, download the file and replace `example.org` with
a dedicated domain in your Cloudflare account. Starting the tunnel replaces
any existing wildcard DNS record for that domain.

```bash
mkdir -p ~/archivebox-cloudflare/etc/cloudflared
cd ~/archivebox-cloudflare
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
            nofile: 8192  # concurrent replay files, SQLite connections, and capture hooks
        volumes:
            - ./data:/data
            # Optional rclone storage. Enable the volumes block below too.
            # - archive:/data/archive
        environment:
            BASE_URL: https://example.org
            SERVER_SECURITY_MODE: safe-subdomains-fullreplay
            PERMISSIONS: public
            PUBLIC_ADD_VIEW: "False"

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
#             vfs_cache_mode: full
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

To save links from chats, enable [ArchiveBox Chat Bot](#notifications-and-private-access)
in the same Compose file. These related projects have their own deployments.

| Service | When to use it |
| --- | --- |
| [ArchiveBox Hub](https://github.com/ArchiveBox/archivebox-hub#initial-setup) | Share services such as TLSNotary, favicons, AI inference, and Sonic across multiple ArchiveBox servers. Deploy Hub once for the fleet. |
| [ArchiveBox Proxy](https://github.com/ArchiveBox/archivebox-proxy#installation) | Capture pages as you browse, cache downloads, and replay archived responses. Use the [Proxy Compose file](https://github.com/ArchiveBox/archivebox-proxy/blob/main/docker-compose.yml) for a server with recording enabled, or run the [Proxy plugin on Hub](https://github.com/ArchiveBox/abx-plugins/tree/main/abx_plugins/plugins/proxy/hub). |
| [ArchiveBox Live](https://github.com/ArchiveBox/ArchiveBox/tree/dev/bin/live) | Let visitors try ArchiveBox in a virtual machine in their browser. Each visitor gets a separate collection. |
| [Gatus](https://github.com/ArchiveBox/docker-archivebox/tree/main/status) | Monitor availability and response times for the web UI, admin, API, and other public services. |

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

For remote storage, [install the rclone Docker volume plugin](Setting-Up-Storage#option-b-running-rclone-with-the-docker-storage-plugin)
and configure your remote before the first start. Uncomment `- archive:/data/archive`
and the bottom `volumes` block in `docker-compose.yml`. Set `remote` to your
archive path and match `uid` and `gid` to the owner of `./data`.

For an existing collection, [move and verify the captures](Setting-Up-Storage#rclone)
before enabling the volume. Mounting it hides the local contents of `./data/archive`.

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
