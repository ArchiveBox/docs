# Production Setup

Run ArchiveBox and `cloudflared` on the same Docker Compose network. Cloudflare
provides public HTTPS and routes the web UI, admin, API, and isolated snapshot
replay to ArchiveBox over one HTTP/2 tunnel. Keep SQLite on local storage.

```text
Browser → Cloudflare HTTPS → cloudflared (argo) → http://archivebox:5797
```

Compose sets the open file limit to 8192 for concurrent previews, SQLite
connections, and capture hooks. Outside Docker, set `ulimit -Sn 8192` in your
service startup script before `exec archivebox server`.

## Domain and DNS

Choose a dedicated domain in your Cloudflare account and replace `example.org`
throughout this guide. The tunnel sets the wildcard DNS record `*.example.org`
with `--overwrite-dns`. This replaces any existing record for that wildcard.
The bare domain stays unrouted.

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

## docker-compose

Create a deployment directory on your Linux Docker host.

```bash
mkdir -p ~/archivebox-cloudflare/etc/cloudflared
cd ~/archivebox-cloudflare
```

[Get a Cloudflare certificate](https://dash.cloudflare.com/argotunnel) for your
domain and save it as `./etc/cloudflared/cert.pem`. Give the container access
to the certificate and a private directory for its tunnel credentials.

```bash
sudo chown 65532:65532 ./etc/cloudflared ./etc/cloudflared/cert.pem
sudo chmod 700 ./etc/cloudflared
sudo chmod 600 ./etc/cloudflared/cert.pem
```

Save this as `docker-compose.yml`. The `argo` service creates the tunnel,
routes the wildcard, and connects directly to `http://archivebox:5797`.

**For a private collection**, set `PERMISSIONS: private` and
`PUBLIC_INDEX: "False"` before the first capture. Cloudflare Tunnel provides
connectivity. Configure Cloudflare Access separately for authentication.

```yaml
services:
    archivebox:
        image: archivebox/archivebox:dev
        restart: unless-stopped
        ulimits:
            nofile: 8192  # concurrent replay files, SQLite connections, and capture hooks
        # Use the image's entrypoint and server --init command.
        # No ports: cloudflared reaches port 5797 on the default Docker network.
        volumes:
            - ./data:/data
            # Production also mounts remote archive storage here. Optional:
            # - /mnt/archivebox-archive:/data/archive
        environment:
            BASE_URL: https://example.org
            SERVER_SECURITY_MODE: safe-subdomains-fullreplay
            PERMISSIONS: public
            PUBLIC_ADD_VIEW: "False"

    argo:
        image: cloudflare/cloudflared
        # An empty --output keeps tunnel creation from treating the log format as an export format.
        command: >-
            tunnel --output= --no-autoupdate --loglevel info --retries 15 --protocol http2
            --overwrite-dns --hostname *.example.org --url http://archivebox:5797
            --name archivebox.example.org
        volumes:
            - ./etc/cloudflared:/etc/cloudflared
        cpus: 4
        mem_limit: 2048m
        restart: always
```

## rclone

To store captures remotely, follow [Setting Up Storage](Setting-Up-Storage#rclone)
to mount the archive at `/mnt/archivebox-archive` on the host. Verify that the
mount is ready before uncommenting the `/data/archive` volume in
`docker-compose.yml`. Keep the database and browser profiles in the local
`./data` directory.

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

## Start and verify

Run these commands from the deployment directory after replacing the example domain.

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 argo
```

Open `https://admin.example.org/admin/` to complete setup and create your admin.
Check `https://web.example.org`, sign in on the admin hostname, and open a saved
capture. Confirm its raw HTML loads from a `snap-…` hostname with valid HTTPS.

## Notifications and private access

The example omits account-specific Cloudflare Access and WAF policies. If you
use Access, authorize unattended clients with a Service Auth policy and service
token. Keep the service token separate from `cert.pem`.
See the [Changedetection guide](Change-Detection#cloudflare-choose-the-shortest-connection)
for notification headers and tests. Services on the same trusted Docker network
can call ArchiveBox internally with its API key.
