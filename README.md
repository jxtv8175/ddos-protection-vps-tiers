# DDoS Protection VPS: Is It Free, $3/Month, or $99/Month? What Each Tier Actually Scrubs, Which Layer It Stops, and When the Upgrade Is a Waste

DDoS protection on a VPS is rarely free in the sense you'd hope. OVHcloud includes it on every VPS at no extra charge but publishes no scrubbing capacity. Liquid Web gives you a free Standard tier capped at 2 Gbps of Layer 4 volumetric traffic, then charges $99/month per server to reach 10 Gbps and $499/month per account for what it calls complete Layer 4 protection. FranTech's consumer brand BuyVM sells protection as a **$3/month add-on per protected IPv4**, with a separate BGP session product starting at $50/month that advertises 100 Gbit+ of filtering.

Those four numbers describe four different things. Treating them as a leaderboard is how people end up paying for capacity they'll never use, or buying a $3 add-on and assuming it covers an HTTP flood that never generates a traffic spike at all.

This article sorts out what each option actually covers, which layer it stops at, what the billing really looks like on a FranTech VPS, and the hidden constraints that only show up in provider documentation. Every price below is dated, and nothing is quoted from a page I couldn't verify.

## Quick pick: match the plan to the attack you're actually facing

> **Most readers:** if you want a cheap KVM slice with a separately protected IP, BuyVM/FranTech's Ryzen KVM 512MB runs **$3.00/month** with 1 vCPU, 512 MB RAM, 10 GB NVMe and unmetered 1 Gbps, and the DDoS Protected IP adds **$3.00/month per IP**. That's the cheapest verified path to a scrubbed address in this comparison.
>
> **If you need a published Gbps ceiling and managed support:** Liquid Web's Advanced tier at **$99/month per server** buys a 10 Gbps Layer 4 ceiling.
>
> **If you just need CDN-level filtering in front of a small site:** a free CDN plus firewall rules costs nothing and handles most volumetric noise before it reaches your box.

👉 [See FranTech's current VPS plans and DDoS-protected IP pricing](https://my.frantech.ca/aff.php?aff=7343)

## FranTech (BuyVM) plans and protection add-ons, as verified

FranTech sells through its own client area, and the consumer-facing brand is BuyVM. One thing to know before the table: the site currently lists **7 VPS plans**, but public pricing could only be verified for two of them as of late October 2026, and the small slices go out of stock regularly. Everything below is either from the official cart or from a dated third-party review, and the order page is the only price that counts.

| Plan or add-on | Core specs | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| Ryzen KVM 512MB | 1 vCPU, 512 MB RAM, 10 GB NVMe, unmetered 1 Gbps, 1 IPv4 + /48 IPv6 | $3.00/mo | Monthly | [Check current price](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 1GB | 1 GB RAM, Windows Server template included at no licence charge, unmetered 1 Gbps | $5.00/mo | Monthly | [Check current price](https://my.frantech.ca/aff.php?aff=7343) |
| DDoS Protected IP | One protected IPv4, activated in the Stallion panel | $3.00/mo per IP | Monthly | [Add protection to a slice](https://my.frantech.ca/aff.php?aff=7343) |
| Block Storage Slab | 256 GB NVMe-cached, attach/detach without reboot | $1.25/mo | Monthly | [See storage options](https://my.frantech.ca/aff.php?aff=7343) |
| Automated nightly backups | Optional add-on | 10% of plan price/mo | Monthly | [See backup pricing](https://my.frantech.ca/aff.php?aff=7343) |
| DDoS Protected BGP Session | 100 Gbit+ filtering, Anycast available, requires a KVM slice and your own IP space | from $50.00/mo | Monthly | [See BGP session details](https://my.frantech.ca/aff.php?aff=7343) |

Two more items sit in the same cart and matter only to network operators: a **/24 IPv4 lease at $125.00/month** and a **/48 IPv6 lease at $0.00/month**, both requiring an ARIN organization record. If you don't already run your own ASN, skip them.

The infrastructure details worth knowing: KVM virtualisation, four data centre locations across two countries (Bern, Las Vegas, Miami, New York), genuinely unmetered 1 Gbps with no per-gigabyte charges, and a 3-day money-back window. Trustpilot sits at **3.8 out of 5 across 948 reviews**, which is mediocre-to-fine for the budget segment and not something to gloss over. BuyVM/FranTech was also reportedly acquired by Cloudzy in 2025, so if long-term ownership stability is a factor in your decision, that's a data point to weigh rather than a dealbreaker.

## How the $3 DDoS add-on actually works, step by step

This is where most write-ups stop at "BuyVM includes DDoS protection" and leave you to discover the mechanics yourself. The official wiki is more specific, and the details change how you should budget.

Protection is tied to an IP, not to the server. Your slice ships with a normal IPv4. To get filtered traffic you activate a **DDoS Protected IP** at $3/month, then point the VM at it. The documented sequence is:

1. Open Stallion (the custom control panel), select the server, go to **Networking**.
2. Activate the DDoS Protected IP and turn off the unprotected one if you no longer need it.
3. In the **Main IP Address** dropdown, select the protected IP and save. This makes the address get handed out over DHCP.
4. Reboot the VPS or restart networking.
5. Run `curl ipinfo.io` and confirm the protected address shows up. On Windows Server 2016 the same command in Command Prompt works; on 2012 you may need to hit the site in a browser.

Miss step 3 and you'll have paid for a protected IP that your server never uses. That's a $36/year mistake made silently, and it doesn't appear in the marketing copy.

Two more mechanics from the same documentation:

- Firewall rules can take **up to 5 minutes to apply**, so don't panic-refresh when a rule seems ignored.
- Under **Configure DDoS Protection → Application Filters**, you can attach filters that inspect traffic above Layer 4. That's the piece that matters for HTTP floods and slow-connection attacks, and it's the reason a $3 add-on isn't automatically useless against them.
- Anycast is available, up to 5 addresses, assigned per VM and bound to `eth0:0` with address and netmask only.

At the top end, the **$50/month DDoS Protected BGP Session** is a different product for a different customer. It requires you to already have a KVM slice and your own IP addresses, and it advertises 100 Gbit+ of protection. That's the only figure FranTech publishes, and it describes the capacity behind a BGP session, not what your $3 protected IP gets.

👉 [Start with a $3/month Ryzen slice and add a protected IP](https://my.frantech.ca/aff.php?aff=7343)

## Scrubbing capacity: four numbers, four different meanings

Nobody publishes a comparable DDoS figure, because "Gbps" gets used for at least three distinct things. Read this table by the middle column, not the right one.

| Provider and tier | What the number describes | Verified figure | As of |
| --- | --- | --- | --- |
| Liquid Web Standard | Per-server Layer 4 volumetric ceiling, free with every VPS | Up to 2 Gbps | Feb 2025 |
| Liquid Web Advanced | Per-server ceiling, paid | Up to 10 Gbps at $99/mo per server | Feb 2025 |
| Liquid Web Premium | Per-account, "complete" Layer 4 protection, no Gbps published | $499/mo per account | Feb 2025 |
| Vultr | Added mitigation capacity per instance | 10 Gbps per instance | Jan 2022 doc |
| OVHcloud | Network-wide, described as unmetered, no figure given | No number published | Undated page |
| FranTech BGP session | Capacity behind a protected BGP session | 100 Gbit+ | Current cart page |

The Vultr figure is the one most often misquoted. Its documentation is dated **13 January 2022**, and it describes 10 Gbps of added mitigation capacity per instance, traffic rerouted to an Attack Mitigation Farm generally within 60 seconds. That same document lists higher protection levels as "Coming Soon." Quoting it as current Vultr policy in 2026 would be wrong, and it's included here only to explain how per-instance capacity is counted.

Liquid Web's tiering is the rare case where a host publishes what each dollar buys: the free tier covers small targeted attacks up to 2 Gbps of Layer 4 volumetric traffic, $99/month per server extends that to 10 Gbps, and $499/month per account covers complex or sustained attacks with no published ceiling. If your site has never seen more than a few hundred Mbit, the Advanced tier is $99/month for headroom you will not touch.

OVHcloud sits at the other extreme. Every VPS includes protection at no extra cost, described as unmetered, with no Gbps figure anywhere. The same page states plainly that **"no solution can guarantee 100% mitigation in all cases,"** and that effectiveness depends on attack size and complexity, scrubbing capacity, and vulnerabilities in your own application. That sentence is the most honest thing in this entire comparison and worth remembering the next time a provider promises perfection.

## Which layer gets filtered, and why Slowloris slips past cheap protection

Layer 3 and Layer 4 filtering handles floods that try to exhaust bandwidth or connection state. It does nothing for attacks that look like ordinary requests. The gap between those two categories is where most small-site owners get surprised.

Vultr's documentation is explicit that its protection works against **Layer 3 and Layer 4 attacks**, covering both TCP and UDP. That's a hard boundary, not a footnote. Liquid Web's published tiers are also framed around Layer 4 volumetric attacks, with the free tier capped at 2 Gbps.

Now consider what sits above that line. Protocol attacks like **SYN floods** send connection requests that never complete, so your server keeps waiting and burning memory until it falls over. **Slowloris** opens multiple connections and dribbles data at an agonising rate, holding them open indefinitely. It is, per Liquid Web's own technical write-up, especially effective against Apache and Nginx. Neither attack necessarily produces a traffic spike, which means volumetric scrubbing can watch the whole thing happen without flinching.

Application-layer attacks follow the same logic: HTTP floods and DNS query floods don't need volume, they need request volume your app can't refuse. Mitigating them takes web application firewalls, rate limiting, connection timeouts and intrusion detection, not a bigger pipe.

So when you evaluate a "DDoS protected VPS," ask which layers are named. A provider that only says "DDoS protection included" without specifying layers is telling you almost nothing. FranTech's Application Filters feature is the mechanism that reaches above Layer 4, and it's the reason the $3 add-on can be worth more than its price suggests, provided you configure it.

## The constraints that only appear in the documentation

Four things bite people after they've paid, and none of them are on a pricing page.

**DNS resolver binding.** Vultr's DDoS protection requires your server to use Vultr's recursive resolver at **108.61.10.10**, configured automatically via DHCP by default. If you've customised your network config, you have to verify it yourself or protection won't apply. A protection feature that silently depends on your DNS settings is exactly the sort of thing you discover mid-attack.

**Own IPs only.** Vultr monitors all IP space for attacks but performs mitigation only for Vultr-owned addresses. Third-party IP space it monitors can be automatically null-routed if an attack crosses certain thresholds. Translation: your "protected" VPS can still go dark if you're announcing someone else's addresses.

**Refund windows are short.** FranTech's is **3 days**. That's enough to test whether a slice boots and whether the protected IP activates correctly, and not much more. Budget an afternoon for verification, not a week.

**Stock and support hours.** Small BuyVM slices are frequently out of stock, and support runs on tickets with weekday coverage, weekend tickets typically answered within a couple of hours, plus a community Discord. If you need a phone number at 3 a.m., this isn't it. No uptime SLA is published either.

👉 [Verify current stock and the 3-day refund terms on the order page](https://my.frantech.ca/aff.php?aff=7343)

## Who should not buy this

If you run a personal blog that has never been attacked, $3/month for a protected IP plus $3/month for the slice is $72/year spent on a problem you don't have yet. A free CDN in front of the site, closed unused ports, SSH key authentication, a rate limit on your login endpoint and a clean backup will handle more real incidents than an unfiltered scrubbing tier you never configured.

If your threat model is purely application-layer, a CDN with WAF rules does more per dollar than any host-level Layer 4 scrubber. Bluehost's approach illustrates the pattern: every VPS plan bundles Cloudflare CDN integration so filtering happens before traffic reaches the server, alongside behavioural analysis and IP reputation checks.

If you need a contractual uptime guarantee, a published scrubbing SLA, or 24/7 phone support, none of the budget options here qualify. FranTech publishes no SLA, and OVHcloud's own documentation concedes that perfect mitigation doesn't exist.

And if you need more than one or two protected addresses, do the arithmetic first. At $3/month per IP, protecting a /29 costs more per month than most of the VPS plans themselves. That's when the $50/month BGP session, which assumes you already have your own IP space, starts to make sense.

## Pre-order checklist

Before you check out on any DDoS-protected VPS, confirm these six things:

1. **Which layer is covered.** Layer 3/4 only, or is there an application filter you can actually configure?
2. **What the capacity number measures.** Per server, per instance, per account, or network-wide. They aren't comparable.
3. **Whether protection is per IP or per server.** FranTech charges per protected IPv4, which changes your cost if you run multiple addresses.
4. **What you must change on the server.** A DNS resolver, a main IP setting, a DHCP renewal. Protection that isn't active does nothing.
5. **The refund window.** Three days means test immediately, not eventually.
6. **Backups.** FranTech's nightly backups cost 10% of the plan price per month. A DDoS attack is often cover for something else, and a clean restore point is what saves you when it is.

For a cheap KVM slice where you control the IP-level filtering yourself, the FranTech combination is the most affordable verified option in this comparison: **$3.00/month for the 512MB Ryzen slice, $3.00/month for the protected IP**, unmetered bandwidth, and Application Filters available in the panel once you've activated it. For anything that needs a published Gbps ceiling and a support team that alerts you mid-attack, Liquid Web's Advanced tier at $99/month per server is the clearer purchase.

👉 [Check FranTech's current VPS plans, protected IP pricing and stock](https://my.frantech.ca/aff.php?aff=7343)
