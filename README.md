# samo-proxy

The internet-facing edge for a [samo-server](https://github.com/bouliehaan/samo-server)
that lives behind a VPN. It runs `cloudflared` on a box whose default route is
the plain WAN — instead of inside the VPN, which is a tunnel in a tunnel — and
while it is sitting on that boundary it compresses JSON, sizes artwork and
re-encodes lossless audio.

Nothing here is part of samo-server, and samo-server has no knowledge of it. The
only coupling is a URL, so you can stop this stack, or never deploy it at all,
without breaking anything.

```
     phone / laptop / browser
              │  HTTPS, terminated at Cloudflare's edge
       Cloudflare edge
              │  the tunnel
  ┌───────────┴──────────────┐
  │  EDGE BOX — no VPN       │   cloudflared + samo-proxy
  └────────────┬─────────────┘   gzip · artwork sizing · FLAC→Opus · cache
               │  LAN, plain HTTP
  ┌────────────┴─────────────┐
  │  SAMO BOX — ProtonVPN    │   samo-server :6969
  └──────────────────────────┘
```

## Install

On a Linux box with Docker (if not: `curl -fsSL https://get.docker.com | sudo
sh`). With no VPN in the picture that can be the samo-server machine itself;
with one, it is a box that is **not** behind it.

The one thing it needs from you is a Cloudflare tunnel, and Cloudflare's
dashboard makes one in a minute: **Zero Trust → Networks → Tunnels → Create a
tunnel → Cloudflared**, name it, and copy the token out of the install command
it shows you (the long string after `--token`). Under **Public hostnames**, add
your hostname with service **HTTP** and URL **localhost:6767**. Then:

```bash
sudo SAMOPROXY_TUNNEL_TOKEN=<the token> docker compose -f oci://ghcr.io/bouliehaan/samo-proxy:compose up -d -y
```

It finds samo-server on the LAN by itself, the same way the Android and desktop
clients do, so there is no address to set. If your server is somewhere a
broadcast cannot describe, say so on the same line with
`SAMOPROXY_ORIGIN=http://192.168.20.50:6969`. Updating is the same line with
`--pull always` on the end.

**Already running a locally-managed tunnel** — a `config.yml` plus a
credentials JSON rather than a token? Leave the token out and put those two
files in `/etc/samo-proxy/cloudflared/`, or point `SAMOPROXY_TUNNEL_DIR` at
wherever you keep them; cloudflared finds the config there by itself:

```bash
sudo SAMOPROXY_TUNNEL_DIR=/opt/samo-proxy/cloudflared \
  docker compose -f oci://ghcr.io/bouliehaan/samo-proxy:compose up -d -y
```

It has to be an absolute path. Moving an existing tunnel across without
recreating it is [docs/DEPLOY.md](docs/DEPLOY.md).

Both containers run with host networking: samo-proxy binds `127.0.0.1:6767`,
cloudflared reaches it there, and nothing on the LAN can reach it at all. That
is also what lets it broadcast for samo-server — a container on Docker's default
bridge cannot.

Running it without Docker:

```bash
go run ./cmd/samo-proxy
```

`ffmpeg` is a hard runtime dependency; it is the whole reason this is a Go
service rather than a Caddy config.

## Configuration

Every default is correct for the topology above. In practice only
`SAMOPROXY_ORIGIN` ever needs setting.

| Variable | Default | Notes |
|---|---|---|
| `SAMOPROXY_ADDR` | `127.0.0.1:6767` | Loopback, so only cloudflared on the same host can reach it |
| `SAMOPROXY_ORIGIN` | *(discovered)* | samo-server on the LAN. Found by UDP broadcast when unset; set it only for a server a broadcast cannot reach |
| `SAMOPROXY_FORWARDED_PROTO` | `https` | What to tell samo-server the client's scheme was |
| `SAMOPROXY_TRUST_FORWARDED_FROM` | `127.0.0.0/8,::1/128` | Whose `CF-Connecting-IP` to believe |
| `SAMOPROXY_TRANSCODE` | `true` | |
| `SAMOPROXY_TRANSCODE_CODEC` | `opus` | `opus`, `aac` or `mp3` |
| `SAMOPROXY_TRANSCODE_BITRATE` | `128` | kbps |
| `SAMOPROXY_TRANSCODE_LOSSY` | `false` | Also re-encode lossy sources |
| `SAMOPROXY_IMAGE_DEFAULT_WIDTH` | `768` | `0` disables injection |
| `SAMOPROXY_CACHE_DIR` | `/var/cache/samo-proxy` | |
| `SAMOPROXY_CACHE_MAX_MB` | `16384` | LRU eviction above this |
| `SAMOPROXY_COMPRESS_MIN_BYTES` | `1024` | Below this, gzip costs more than it saves |
| `SAMOPROXY_FFMPEG` | `ffmpeg` | |
| `SAMOPROXY_TUNNEL_TOKEN` | *(unset)* | A dashboard tunnel's token. Unset, cloudflared uses the `config.yml` in `SAMOPROXY_TUNNEL_DIR` |
| `SAMOPROXY_EGRESS_TOKEN` | *(unset)* | Shared secret. **Setting it is what turns egress on.** |
| `SAMOPROXY_EGRESS_ADDR` | `0.0.0.0:6768` when a token is set | Egress listener |
| `SAMOPROXY_EGRESS_ALLOW_HOSTS` | Deezer image CDN only | Closed list; exact host or `.suffix` |
| `SAMOPROXY_LOG_LEVEL` | `info` | |

Responses carry `X-Samo-Proxy-Transcode` (`opus@128k` or `passthrough`) and
`X-Samo-Proxy-Cache` (`hit` / `miss`), which is the quickest way to confirm from
a client that the pipeline is doing what you expect.

## Trust

The one security-critical setting is `SAMOPROXY_TRUST_FORWARDED_FROM`.

samo-server keys its brute-force lockout on `CF-Connecting-IP`. Cloudflare's
edge overwrites that header on every request, so what `cloudflared` hands us is
trustworthy — **but only because it came from cloudflared**. Anything else that
can reach this port gets to pick its own rate-limit bucket, and an attacker with
an unlimited supply of buckets has defeated the per-IP lockout.

So samo-proxy binds loopback and trusts loopback. cloudflared is on the same host
stack and reaches it there; nothing on the LAN can reach it at all.

That is tighter than what this used to do, which was trust a pinned compose
subnet — every container on the host, and one that silently stopped trusting
cloudflared if Docker's address pool drifted. It surfaced as every client sharing
one rate-limit bucket rather than as an error.

## Letting the samo box out, narrowly

Off unless you set `SAMOPROXY_EGRESS_TOKEN`. It opens a CONNECT proxy the samo
box can use to reach the few hosts that refuse its VPN exit address — Deezer's
image CDN is the case that forced it. Only allow-listed hosts, only CONNECT,
only ports 80 and 443, never into the LAN.

**Traffic through that door does not go through the VPN**, and an artwork URL
names an artist in your library. The tradeoff, and how samo-server falls back
when the proxy is not there, are in
[docs/DESIGN.md](docs/DESIGN.md#letting-the-samo-box-out-narrowly).

## Docs

- [docs/DESIGN.md](docs/DESIGN.md) — why the edge box exists, what the proxy
  does to each kind of response and what it deliberately leaves alone, the
  egress door, why none of this needs a certificate, the cache keys, and the
  three slow-link problems that live in the Android client where no proxy can
  reach them.
- [docs/DEPLOY.md](docs/DEPLOY.md) — moving an existing Cloudflare tunnel onto
  the edge box without recreating it, and the cutover order.
