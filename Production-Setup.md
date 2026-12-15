# Production Setup

This redacted example shows how the public ArchiveBox demo serves the web UI,
admin, API, and isolated snapshot replay on separate hostnames. Docker Compose
runs ArchiveBox and a `cloudflared` sidecar named `argo` on a shared network.
The tunnel connects over HTTP/2. The host keeps SQLite local and can mount
remote archive storage with `rclone`.

```text
Browser → Cloudflare HTTPS → cloudflared (argo) → http://archivebox:5797
```

## Domain and DNS

Choose a dedicated domain in your Cloudflare account. Replace `example.org`
throughout this guide. The base URL defines the hostname namespace. The bare
domain stays unrouted.

| Hostname | Purpose |
| --- | --- |
| `admin.example.org` | Setup, login, and administration |
| `web.example.org` | Public web UI |
| `api.example.org` | API |
| `snap-<id>.example.org` | Isolated JavaScript replay for one snapshot |
| `demo.example.org` | Optional alias for the web UI |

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

Save the following as your complete `docker-compose.yml`. Combining it with
the default Compose file would retain the published port. The demo uses the
`dev` image. You can pin a compatible stable image or digest instead.

**For a private collection**, set `PERMISSIONS: private` and
`PUBLIC_INDEX: "False"` before the first capture. Cloudflare Tunnel provides
connectivity. Configure Cloudflare Access separately for authentication.

```yaml
# Redacted production layout; certificate, tunnel, and DNS setup are below.
# Use this as the complete docker-compose.yml, not as an override.
services:
    archivebox:
        image: archivebox/archivebox:dev
        restart: unless-stopped
        ulimits:
            nofile: 8192  # headroom for concurrent replay files, SQLite connections, and capture hooks
        # Use the image's entrypoint and server --init command.
        # No ports: cloudflared reaches port 5797 on the default Docker network.
        volumes:
            - ./data:/data
            # Production also mounts remote archive storage here. Optional:
            # - /mnt/archivebox-archive:/data/archive
        environment:
            BASE_URL: https://example.org
            SERVER_SECURITY_MODE: safe-subdomains-fullreplay
            # Matches the public demo. For a private collection, change to private
            # and set PUBLIC_INDEX=False before capturing anything.
            PERMISSIONS: public
            PUBLIC_ADD_VIEW: "False"

    argo:
        image: cloudflare/cloudflared:latest
        restart: always
        user: "65532:65532"
        command: tunnel --no-autoupdate --config /etc/cloudflared/config.yml run
        volumes:
            # Obtain the account cert.pem with: cloudflared tunnel login
            # Then: cloudflared tunnel create archivebox
            # Login saves ~/.cloudflared/cert.pem; create saves <UUID>.json there.
            # Copy only <UUID>.json here, alongside config.yml (see the credential setup below).
            # cert.pem manages tunnels/DNS; the JSON credentials run this tunnel.
            - ./etc/cloudflared:/etc/cloudflared:ro
```

## rclone

To store captures remotely, follow [Setting Up Storage](Setting-Up-Storage#rclone)
to mount the archive at `/mnt/archivebox-archive` on the host. Verify that the
mount is ready before uncommenting the `/data/archive` volume in
`docker-compose.yml`. Keep the database and browser profiles in the local
`./data` directory.

For large S3 or Backblaze B2 mounts, [ArchiveBox’s patched rclone](https://github.com/ArchiveBox/rclone#readme)
can look up a snapshot without listing every sibling directory.

## cloudflared

### Create the tunnel

Install [cloudflared](https://developers.cloudflare.com/tunnel/downloads/) on the
Docker host. Run the following as your normal login user. On a headless host,
leave `login` running while you open its authorization URL on your workstation.

```bash
# Downloads the account certificate into ~/.cloudflared/cert.pem.
cloudflared tunnel login
# Creates a named tunnel and ~/.cloudflared/<TUNNEL_UUID>.json.
cloudflared tunnel create archivebox
```

Record the UUID printed by `create`. Keep the account certificate
`~/.cloudflared/cert.pem` in your protected login directory. It authorizes tunnel
and DNS management. The sidecar only needs the tunnel JSON credential.
Keep both credentials and the collection data out of Git.
See [Cloudflare credential permissions](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/tunnel-permissions/).

### Configure ingress

Save this as `etc/cloudflared/config.yml`. Replace the domain and both UUID
placeholders, including the JSON filename. Keep `http://archivebox:5797` as the
origin. Compose resolves `archivebox` on the shared network and Cloudflare
handles browser-facing HTTPS. Only the optional `demo` alias rewrites the Host
header. The wildcard route preserves each snapshot hostname.

```yaml
# Replace example.org and both placeholder UUIDs with your own values.
tunnel: 00000000-0000-4000-8000-000000000000
credentials-file: /etc/cloudflared/00000000-0000-4000-8000-000000000000.json
protocol: http2

ingress:
    # Optional public-demo alias; only this alias rewrites the origin Host header.
    - hostname: demo.example.org
      service: http://archivebox:5797
      originRequest:
          httpHostHeader: web.example.org
    - hostname: web.example.org
      service: http://archivebox:5797
    - hostname: admin.example.org
      service: http://archivebox:5797
    - hostname: api.example.org
      service: http://archivebox:5797
    # Includes snap-<id>.example.org for isolated archived JavaScript replay.
    # Preserve the requested Host here: do not rewrite all requests to web/admin.
    - hostname: "*.example.org"
      service: http://archivebox:5797
    - service: http_status:404
```

From the deployment directory, replace the UUID and install the credential for
the sidecar’s UID and GID. Compose mounts this directory read-only.

```bash
TUNNEL_UUID=00000000-0000-4000-8000-000000000000
sudo install -m 600 -o 65532 -g 65532 \
    "$HOME/.cloudflared/$TUNNEL_UUID.json" "etc/cloudflared/$TUNNEL_UUID.json"
chmod 755 etc/cloudflared
chmod 644 etc/cloudflared/config.yml
```

### Route DNS

Use the same login user’s account certificate. Check for conflicting DNS
records first. Specific records take precedence over the wildcard. Omit the
`demo` record if you removed the alias from ingress.
See [Cloudflare’s locally managed tunnel workflow](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/create-local-tunnel/).

```bash
cloudflared tunnel route dns archivebox admin.example.org
cloudflared tunnel route dns archivebox web.example.org
cloudflared tunnel route dns archivebox api.example.org
cloudflared tunnel route dns archivebox demo.example.org
cloudflared tunnel route dns archivebox '*.example.org'
```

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

In the demo, requests from San Francisco sometimes went through Atlanta or
London, adding roughly 150–250 ms to uncached requests. Argo Smart Routing
kept those requests near the visitor even though the tunnel itself already
connected to nearby Cloudflare locations.

## Start and verify

Run these commands from the deployment directory after replacing the example domain.

```bash
docker compose config --quiet
docker compose run --rm --no-deps argo tunnel --config /etc/cloudflared/config.yml ingress validate
docker compose run --rm --no-deps argo tunnel --config /etc/cloudflared/config.yml ingress rule https://snap-0123456789ab.example.org/
docker compose up -d
docker compose ps
docker compose logs --tail=50 argo
docker compose exec -T archivebox sh -c 'ulimit -n'
```

The last command should print `8192` with the example Compose file. Loading
a grid of snapshots can open hundreds of files and sockets at once for
thumbnails, SQLite, and remote storage.

Open `https://admin.example.org/admin/` to complete setup and create your admin.
Check `https://web.example.org`, sign in on the admin hostname, and open a saved
capture. Confirm its raw HTML loads from a `snap-…` hostname with valid HTTPS.
Unmatched hostnames should return a 404.

If the grid or previews return HTTP 500, check `docker compose logs archivebox`
for `[Errno 24] Too many open files`. If the limit is low, set `ulimits.nofile`
on the `archivebox` service as shown above and run `docker compose up -d archivebox`.
Recheck the limit and page through the grid while the thumbnails load.

Outside Docker, use `archivebox server` with debug and reload disabled to
run the Uvicorn worker. Set the file limit in the service that starts
ArchiveBox. For example, a macOS `launchd` job can inherit a limit of just
`256` even when your terminal allows more. Put `ulimit -Sn 8192` in the
job’s shell script before `exec archivebox server` and restart the job.

## Notifications and private access

The example omits account-specific Cloudflare Access and WAF policies. If you
use Access, authorize unattended clients with a Service Auth policy and service
token. Keep these credentials separate from `cert.pem` and the tunnel JSON.
See the [Changedetection guide](Change-Detection#cloudflare-choose-the-shortest-connection)
for notification headers and tests. Services on the same trusted Docker network
can call ArchiveBox internally with its API key.
