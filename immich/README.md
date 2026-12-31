# Immich, with public share links

Immich itself is reachable only over the tailnet. People without Tailscale can open the share links you create, through [Immich Public Proxy](https://github.com/alangrainger/immich-public-proxy) (IPP) and Tailscale Funnel.

```
 internet                                                       tailnet
    |                                                              |
    | HTTPS (Funnel)                                               | HTTPS (Serve, no Funnel)
    v                                                              v
tailscale-public --> immich-public-proxy --> immich-server <-- tailscale
          [share_front]              [share_back]      |      [net]
                                                       v [backend]
                                                database, redis
```

`tailscale-public` is a second tailnet node with its own tag. Funnel is never enabled on Immich's own node.

## Setup

Requires Immich 3.0 or newer (IPP exits on older versions) and Docker 28 or newer (for the `isolated` network option).

1. **Tailnet policy.** Create a new tag and allow only that tag to use Funnel:

   ```jsonc
   "tagOwners": { "tag:immich-public": ["autogroup:admin"] },
   "nodeAttrs": [
     { "target": ["tag:immich-public"], "attr": ["funnel"] }
   ],
   "grants": [
     // Only so that your own devices can open share links while on the tailnet
     { "src": ["autogroup:member"], "dst": ["tag:immich-public"], "ip": ["tcp:443"] }
   ]
   ```

   Merge this into the existing policy. **No grant may have `tag:immich-public` as `src`**, directly or through `*`. A default "allow all" rule must go, or the public node can reach the whole tailnet. Also check that the `funnel` attribute does not apply to Immich's own tag. MagicDNS and HTTPS certificates must be enabled.

   Add a test, so that Tailscale refuses to save a policy that breaks this rule:

   ```jsonc
   "tests": [
     {
       // The public Immich node must not reach anything on the tailnet
       "src": "tag:immich-public",
       "deny": [
         // Unused address: catches grants with "*" as dst, also through a "*" src
         "100.127.255.254:9", "100.127.255.254:22", "100.127.255.254:80", "100.127.255.254:443",
         // Real targets: catch grants to one service. List each of your tags,
         // with every port that any grant allows for it
         "tag:immich:22", "tag:immich:443",
         "tag:paperless:22", "tag:paperless:443"
       ]
     }
   ]
   ```

   Replace the example tags with your own; an undefined tag is rejected. If the policy already has `tests`, add only the `{ ... }` entry.

   To see that the test runs, change `deny` to `accept` and save. Tailscale must refuse. Then change it back. (Don't try it with an "allow all" grant: if the test had a mistake, that grant would go live.)

   The test is a safety net, not proof. Tests can't use wildcards for destinations or ports, so a grant to a tag, address or port that isn't listed passes. They also check only TCP unless `proto` is set. Update the list when you add a service, and still look for `tag:immich-public`, `autogroup:tagged` and `*` in every `src`.

2. **`.env`.** Fill in the four `CONF_*_PUBLIC` values, with an OAuth client secret limited to the new tag. See [Tailscale auth keys](../README.md#tailscale-auth-keys) for the key format, Tailnet Lock and emptying the key afterwards.

   The hostname appears in public certificate transparency logs, so assume everyone knows it. Avoid names such as `immich` or your own.

3. **Start** with `docker compose up -d`. This recreates Immich's server, so expect a short interruption.

4. **Immich settings** (Administration > Settings):
   - *Server > External domain*: `https://<CONF_DOMAIN_PUBLIC>`, so that new share links point at the proxy. Links in Immich's notification emails use this domain too, and won't work through the proxy.
   - *Video transcoding > Transcode policy*: *All videos*, then run the transcoding job for *all* assets. Without this, shared videos can reveal where they were filmed ([see below](#location-data-in-videos)). This costs CPU time and disk space.

5. **Check** from a phone on mobile data with Tailscale off:
   - `https://<public domain>/share/healthcheck` says `ok`.
   - `https://<public domain>/api/server/ping` is a 404.
   - A share link opens.
   - Immich's own `https://<CONF_DOMAIN>` does not open.

## For each link you share

Immich's defaults for a new link are permissive: no expiry, no password, downloads allowed.

- Set an **expiry date**.
- Turn **Allow downloads off**. Visitors can still download, but get [copies without metadata](#downloads). With it on, videos download as the original file, including location. Turning *Show metadata* off also turns downloads off in Immich.
- Add a **password** for anything sensitive, and send it through a different channel than the link.
- Use the normal link. Custom URLs (`/s/...`) are disabled in the proxy because they can be guessed.

To revoke access, delete the link in Immich. Images stop loading at once or within two minutes. Whatever a visitor has already saved or cached stays with them.

To stop all public access immediately:

```bash
docker compose stop tailscale-public
```

## Threat model

### What is protected

1. Every photo and video that was not shared, and Immich's accounts and database.
2. Metadata of what was shared, above all location.
3. The rest of the server, the home LAN and the tailnet.

### Who is trusted

| Party | Trusted with |
|---|---|
| Anyone with a share link | That share's content, until it expires or is deleted. The link *is* the credential, so forwarding it forwards access |
| Internet visitors without a link | Nothing |
| IPP (code and image) | The content and passwords of shares that visitors open. Not the rest of the library |
| Immich | Everything. It decides what a share key may access |
| Tailscale, Inc. | Correct DNS, node keys and policy. Funnel relays forward encrypted traffic, since TLS ends in `tailscale-public`. A malicious control plane could still redirect the domain or add nodes; Tailnet Lock limits the latter |
| The Docker host and its admin | Everything |

### Threats and defences

| Threat | Defence | What remains |
|---|---|---|
| Scanning or exploiting Immich from the internet | No route from Funnel to Immich. IPP answers only its own paths; `/api`, `/auth` and everything else are 404 | A bug in IPP that forwards crafted requests |
| Guessing share links | Keys are 50 random bytes. Guessable custom URLs are off | None in practice |
| Opening unshared photos through a valid link | IPP checks each asset against the share, and Immich checks it again | A bug in both |
| Guessing a share password | 10 wrong attempts per address and share in 10 minutes. The attacker also needs the link. Funnel sets the visitor address, so it can't be forged | An attacker with many addresses gets more attempts, so use a long password |
| A leaked link (forwarded, chat history, link previews) | Expiry, password, deletion. `robots.txt` asks search engines to stay out | Anyone with the link gets in until then |
| Location and camera data in photos | IPP metadata display is off, and photos are only served as Immich's re-encoded preview, which has no EXIF | What the picture itself shows |
| Location data in videos | Partly, [see below](#location-data-in-videos) | Depends on two Immich settings |
| Visitors uploading or changing things | IPP has no write path, and its optional upload container is not deployed | - |
| **IPP is compromised** (exploit or malicious image) | No internet, LAN, host, database or tailnet access. The only thing it can reach behind it is Immich, not Immich's Tailscale node. Holds no API key and no `.env` secrets. Non-root, read-only, no capabilities, memory and process limits | It can see shares while visitors open them, and can send requests to Immich's API. Immich's own login then protects the library, so **use strong Immich passwords and update Immich promptly** |
| **`tailscale-public` is compromised** | Cannot reach Immich, only IPP. Its tag has no outgoing grants, which a policy test guards. The host's `DOCKER-USER` rules block LAN and tailnet | It has internet access and can read or alter public traffic, including share links and passwords. It can also try to connect to ports on the host, like most containers here, but would still have to get past each service's own login. Use key-only SSH; blocking containers from the host with a firewall rule is optional extra protection |
| Funnel enabled on the wrong node | The policy allows only `tag:immich-public`, and Immich's own `serve.json` has it off | Editing the policy carelessly |
| Overload | IPP memory and process limits, and Funnel's own bandwidth limits | A flood can take sharing down or keep Immich busy. Stop `tailscale-public` |

Out of scope: a compromised host, a compromised Immich admin or tailnet admin account, container escapes through the kernel, and recipients who misuse what you gave them.

The `DOCKER-USER` rules are not part of this folder. They must be installed on the host as described in [Containers and the host's network access](../README.md#containers-and-the-hosts-network-access).

### Location data in videos

Immich removes metadata from videos only when it transcodes them. By default it transcodes only what browsers can't play, and serves everything else as the original file, **including GPS coordinates, even if "Show metadata" is off**. The proxy cannot change that. Two settings close the gap, and both are needed:

- The transcode policy *All videos*, so that playback uses a clean copy.
- *Allow downloads* off on the link. Otherwise the proxy's download buttons hand out the original video.

Check a video before sharing it: open the link, save the video and look for a location with `exiftool`. Live Photo clips are videos too. Animated GIFs are also served as originals.

### Settings that matter

These differ from IPP's defaults, in [`public-proxy/config.json`](public-proxy/config.json) (restart `immich-public-proxy` after changes):

| Setting | Why |
|---|---|
| `allowDownload: 2` | Shows download buttons on every share, even when the link's *Allow downloads* is off in Immich |
| `maxDownloadQuality: preview` | Photos download as Immich's preview, without EXIF. Otherwise a link that allows downloads returns the original photo with its metadata |
| `allowSlugLinks: false` | Custom URLs can be guessed |
| `trustProxy: 1`, `unlockRateLimit: 10` | Counts wrong passwords per visitor instead of for all visitors together, so one visitor can't lock out the rest |

### Downloads

Visitors can download single items, a selection, or the whole share as a zip. With *Allow downloads* **off** on the link:

- Photos are Immich's preview (about 1440px by default), without EXIF.
- Videos are the transcoded copy, without location once the transcode policy is *All videos*.
- Animated GIFs can't be downloaded, because only the original exists.

To hide the download buttons, set `allowDownload: 0`. Visitors can still save whatever they can view.

To offer originals instead, set `allowDownload: 1` and `maxDownloadQuality: original`. Visitors then get all embedded metadata, including location, for every link that allows downloads.

## Updates

IPP follows its major version tag (`:4`), because only the latest release gets security fixes. Update regularly:

```bash
docker compose pull && docker compose up -d
```
