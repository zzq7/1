# My Shadowrocket

A personal Shadowrocket configuration with categorized rule lists.

## Files

- `Shadowrocket.conf`: main configuration, based on [mogdodo/Shadowrocket lazy_mdd.conf](https://github.com/mogdodo/Shadowrocket/blob/main/lazy_mdd.conf).
- `rules/AI.list`: AI assistants and generative AI services.
- `rules/Streaming.list`: video and music streaming.
- `rules/Social.list`: social networks, messaging communities and forums.
- `rules/Developer.list`: Git hosting, package registries, documentation and developer tools.
- `rules/GoogleMicrosoft.list`: Google and Microsoft overseas services.
- `rules/Cloud.list`: cloud storage, productivity and collaboration.
- `rules/Shopping.list`: overseas shopping, payment and travel services.
- `rules/Gaming.list`: international game platforms and publishers.
- `rules/Proxy.list`: reserved for additional general proxy rules.
- `rules/Direct.list`: supplementary mainland China direct rules.
- `rules/Reject.list`: conservative advertising and tracking-domain blocklist.
- `mihomo/fake-ip-filter.yaml`: optional Fake-IP exclusion list for FlClash/Mihomo clients.

## Install

Add this remote configuration in Shadowrocket:

`https://raw.githubusercontent.com/zzq7/1/master/Shadowrocket.conf`

Keep node subscriptions separately in Shadowrocket's node list. This configuration contains no node credentials or subscription URLs.

## DNS, IPv6 and privacy

- IPv6 is enabled; IPv4 remains preferred for compatibility (`prefer-ipv6 = false`).
- Primary and fallback DNS use Google and Cloudflare DoH through the selected proxy.
- DNS fallback is also proxied; system DNS is not intentionally configured as a fallback.
- Common hard-coded IPv4 DNS endpoints are listed in `hijack-dns`.
- The upstream config's Apple/iCloud system-DNS exceptions have been removed.
- QUIC is blocked only for proxy-routed connections (`block-quic = all-proxy`); this does not globally disable UDP/443.
- In the Shadowrocket app, manually enable **Settings → UDP → Disable STUN**. This reduces STUN-based address exposure but does not guarantee that every WebRTC/ICE path is disabled.

## Rule order

1. Supplementary reject rules.
2. Upstream service-specific rules and categorized proxy rules.
3. Supplementary direct rules.
4. Upstream China rules and GEOIP fallback.
5. Unmatched traffic uses `FINAL,PROXY`.

## Notes

- These lists are supplementary to the upstream BlackMatrix7 and mogdodo rules.
- Domain lists cannot guarantee coverage of every app endpoint; services may add CDN or regional domains.
- If an app stops working, temporarily disable only its category list and reload the configuration to isolate the cause.
- Validate DNS leak results and IPv4/IPv6 egress after importing. Actual behavior can vary by iOS version, Shadowrocket version, network and proxy node.
- Do not commit subscription URLs, UUIDs, passwords, private keys or personal node details.

## Attribution

The base configuration and upstream rule sets retain their respective authors' licenses and attribution. Custom supplementary lists are maintained in this repository.

## 3x-ui Mihomo global routing

Use this URL in **3x-ui → Global routing rules HTTPS URL**:

`https://raw.githubusercontent.com/zzq7/1/master/mihomo/hrules-standard.yaml`

The file defines the Mihomo proxy groups and routing-rule order. The rule-provider files are intentionally fetched from their upstream Hrules URLs, while the China IP provider is fetched from MetaCubeX. This keeps the main profile under this repository without duplicating upstream rule data.

- 3x-ui continues to generate and retain its VPN node entries.
- This remote profile contributes proxy groups, rule providers and rules, as supported by the 3x-ui global-routing feature.
- Provider refresh interval is 6 hours.
- Changes to upstream provider files can take effect on their next refresh; changes to this repository's main YAML take effect after 3x-ui refreshes/reloads the global routing profile.
- Upstream project: [hcloudlab/Hrules](https://github.com/hcloudlab/Hrules).

## FlClash / Mihomo Fake-IP exclusions

The optional list is maintained separately at:

`https://raw.githubusercontent.com/zzq7/1/master/mihomo/fake-ip-filter.yaml`

Merge its `fake-ip-filter` entries into the **client-side** FlClash/Mihomo `dns.fake-ip-filter` section. This file is not part of the 3x-ui global-routing profile: that profile imports proxy groups and routing rules, not client DNS settings.

The list includes the apex domains and subdomains of `luckyt.cn` and `zzq7749.top`, local/private network names, and selected Microsoft China / Windows update endpoints. Microsoft China endpoints are based on [Microsoft's official 21Vianet endpoint documentation](https://learn.microsoft.com/zh-cn/microsoft-365/enterprise/urls-and-ip-address-ranges-21vianet).

Important: excluding a domain from Fake-IP only makes the DNS answer real; it does **not** force the connection to `DIRECT`. Actual routing is still controlled by the client's routing rules. Avoid adding broad global suffixes such as `+.microsoft.com` or `+.live.com` without a specific reason, because those also cover international services that may need proxy routing.


## User-owned domains: real DNS and direct routing

The domains `zzq7749.top` and `luckyt.cn` (including all subdomains) are treated as private/user-owned destinations:

- **Shadowrocket:** the main config uses `always-real-ip` for these domains and adds `DOMAIN-SUFFIX,...,DIRECT` rules.
- **Mihomo / Clash Verge Rev / FlClash:** merge `mihomo/fake-ip-filter.yaml` into the client-side `dns.fake-ip-filter` section, and use the shared `mihomo/hrules-standard.yaml` routing profile, which places both domain-suffix DIRECT rules before other routing rules.
- The DNS exclusion makes the DNS engine return the actual upstream DNS answer instead of a Fake-IP. The DIRECT rule controls the connection path separately; it is important for services mapped to private/Tailscale addresses.
- These are client-side behaviors: importing the shared Mihomo routing profile does not automatically change Shadowrocket DNS settings, and Mihomo DNS settings must be present in each Mihomo client's active DNS configuration.
