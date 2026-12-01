# Minecraft VPS hosting: how much RAM your group needs, what plans actually cost, and where the renewal price bites (full plan table)

Two gigabytes runs a vanilla survival world for five to ten friends. Ten to twenty people on a modded Java server want four. Heavy modpacks with twenty to forty players logging in need eight. Across the hosts we checked, that 2 GB to 16 GB range costs roughly $7 to $53 a month, and the lowest sticker prices usually carry a condition: a two-year prepay, or a discount that ends at renewal.

Hostinger's Game Panel 1 shows the pattern clearly. It is $6.99/mo only if you pay $167.76 upfront for 24 months, and the same plan renews at $11.99/mo, a 71.5% step up. Cloudzy's $7.48 entry price is a flat 50% off its own $14.95 list.

FranTech sells Ryzen KVM slices with every core clocked at 3.9 GHz or higher and unmetered 1 Gbps bandwidth, from $3.00/mo for 512 MB up to $145/mo for 32 GB. The 4 GB slice, which covers a modded server for ten to twenty people, runs $20/mo month to month with nothing to prepay.

> **Most readers land here:** the LV Ryzen KVM 4GB at $20/mo for a Forge or Fabric server with 10–20 players, or the 2GB slice at $10/mo for vanilla with under ten friends. Both bill monthly. 👉 [See FranTech's current KVM plan list and monthly prices](https://my.frantech.ca/aff.php?aff=7343)

## FranTech's KVM plan list, in full

The cart page lists the Las Vegas Ryzen line as follows. Prices are USD per month, shown as "starting from", and billing is monthly rather than a multi-year contract.

| Plan | RAM & CPU | Storage & network | Price | Order |
| --- | --- | --- | --- | --- |
| LV Ryzen KVM 512MB | 512 MB DDR4 · 1 core @ 3.9 GHz+ | 10 GB NVMe · 1 Gbps unmetered | $3.00/mo | [Order the 512 MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 1GB | 1 GB DDR4 · 1 core @ 3.9 GHz+ | 20 GB NVMe · 1 Gbps unmetered | $5.00/mo | [Order the 1 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 2GB | 2 GB DDR4 · 1 core @ 3.9 GHz+ | 40 GB NVMe · 1 Gbps unmetered | $10.00/mo | [Order the 2 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 4GB | 4 GB DDR4 · 1 core @ 3.9 GHz+ | 80 GB NVMe · 1 Gbps unmetered | $20.00/mo | [Order the 4 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 8GB | 8 GB DDR4 · 2 cores @ 3.9 GHz+ | 160 GB NVMe · 1 Gbps unmetered | $38.00/mo | [Order the 8 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 12GB | 12 GB DDR4 · 3 cores @ 3.9 GHz+ | 240 GB NVMe · 1 Gbps unmetered | $56.00/mo | [Order the 12 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 16GB | 16 GB DDR4 · 4 cores @ 3.9 GHz+ | 320 GB NVMe · 1 Gbps unmetered | $75.00/mo | [Order the 16 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 20GB | 20 GB DDR4 · 5 cores @ 3.9 GHz+ | 400 GB NVMe · 1 Gbps unmetered | $95.00/mo | [Order the 20 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 24GB | 24 GB DDR4 · 6 cores @ 3.9 GHz+ | 480 GB NVMe · 1 Gbps unmetered | $115.00/mo | [Order the 24 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 28GB | 28 GB DDR4 · 7 cores @ 3.9 GHz+ | 560 GB NVMe · 1 Gbps unmetered | $130.00/mo | [Order the 28 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 32GB | 32 GB DDR4 · 8 cores @ 3.9 GHz+ | 640 GB NVMe · 1 Gbps unmetered | $145.00/mo | [Order the 32 GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Two details from those spec lists matter more than the headline numbers. Below 8 GB, every slice gets exactly one core, so FranTech's answer to "I need more" is RAM and disk, not cores. And the $3.00 512 MB tier is the only one where the feature list omits DDoS protection; every plan from 1 GB upward lists it as available. Running a public server on the cheapest slice means running it without that filter.

There is also an add-on worth knowing about if you keep long archives: a storage slab of 256 GB on HDD for $1.25/mo, which the site positions for backups and bulk files.

## How much RAM for how many players

| Concurrent players | Vanilla | Paper/Spigot with plugins | Forge/Fabric modpacks |
| --- | --- | --- | --- |
| 1–5 | 2 GB | 2–4 GB | 4 GB |
| 5–10 | 2 GB | 4 GB | 4–6 GB |
| 10–20 | 4 GB | 4–8 GB | 6–8 GB |
| 20–40 | 8 GB | 8 GB | 8–12 GB |

This lines up with what hosts publish. Cloudzy labels its 2 GB plan "small vanilla server, 5–10 players", its 4 GB plan "modded Java, Bedrock, 10–20 players", and its 8 GB plan for "heavy modpacks, 20–40 players". Liquid Web lists 4 GB as the baseline and recommends 6–8 GB once mods are involved. Plugin-heavy Paper networks are the outlier: Cloudzy puts those at 8–16 GB once several worlds or a BungeeCord/Velocity proxy sit in front of the game server.

The translation to FranTech's lineup is direct. Vanilla with a handful of friends: the $10 2 GB slice. Modded with a dozen regulars: $20 gets 4 GB and 80 GB of disk. A public modpack server where twenty-plus people rotate through: $38 for 8 GB, which is also the first tier where a second core appears.

## A four-core plan is not automatically faster than a one-core plan

Minecraft's main tick loop is effectively single-threaded, so clock speed on one core does more for tick rate than a pile of slower cores. Cloudzy states it outright in its FAQ: "Minecraft is single-thread heavy, so single-thread performance matters more than vCPU count." Liquid Web's recommended minimum is a dual-core at 3.0 GHz or higher, which is a modest bar for a game that leans on one thread.

This is where FranTech's spec sheet is unusually informative for a budget host. Every slice lists a 3.9 GHz+ Ryzen core, including the $10 and $20 tiers. LightNode takes a similar approach, labelling all four of its Minecraft tiers "high frequency" vCPU. Most plan tables just print a core count and leave you guessing.

Multi-core scaling is real but narrow. MonoVM publishes Geekbench 6.7.1 results (AMD EPYC 7532, Ubuntu 24.04, kernel 6.8, AMS-01 Haarlem, median of three runs on an idle single-tenant host, re-tested 14 July 2026) where the 2 GB plan scores 2,724 multi-core and the 8 GB plan scores 5,973. Four times the RAM and cores bought about 2.2 times the multi-core score. For a single survival server, most of that headroom sits unused.

Extra cores earn their money in specific situations: pre-generating chunks for a large world, running a proxy plus two backend servers, hosting both a Java and a Bedrock instance side by side, or running several small servers for different friend groups. If none of that describes you, a single fast core with adequate RAM is the better spend.

## Storage and bandwidth are where cheap plans quietly run out

A vanilla world that a few people explore for a year can reach several gigabytes. Add a modpack's jars and configs and you are into double digits. Add weekly backups and you double it again. Disk runs out before RAM does on most small servers.

LightNode's four Minecraft tiers illustrate the trap: from $7.71 up to $52.70, every plan ships the same 50 GB NVMe. Only bandwidth climbs, from 1 TB to 4 TB. Cloudzy scales storage with the plan, from 60 GB at 2 GB RAM to 300 GB at 12 GB. FranTech's list scales too, 10 GB at the bottom to 640 GB at 32 GB, and the 4 GB slice's 80 GB is more room than either of the sub-$15 competitors gives you at the same RAM.

Bandwidth is rarely the binding constraint for a private server. A vanilla server with twenty players uses a small fraction of 1 TB, and FranTech's unmetered 1 Gbps removes the question entirely.

## Java, Bedrock, and the mod loader question

Java Edition uses TCP port 25565. Bedrock uses UDP 19132. Those two lines cover most connection failures people hit on a fresh VPS: the server is running, the firewall rule is for the wrong protocol.

On the software side, the loaders split by purpose. Paper and Purpur are for performance and plugins. Forge and Fabric are for mods, with NeoForge and Quilt as variants. Spigot sits in the plugin camp with a smaller optimization toolkit than Paper. GeyserMC bridges the two editions so Bedrock players can join a Java server.

Cloudzy is explicit that it does not bundle modpacks; you install the loader and drop the jar in yourself. FranTech's slices are the same model: raw KVM with root, an OS of your choice, and no game panel in front of it. Hostinger goes the other direction, with a panel and a claimed 2,000+ modpack library installable in a click. That difference decides more purchases than price does.

## What the rest of the market charges at 2 GB

| Provider | Plan | RAM / vCPU | Storage | Price shown |
| --- | --- | --- | --- | --- |
| FranTech | LV Ryzen KVM 2GB | 2 GB / 1 @ 3.9 GHz+ | 40 GB NVMe | $10.00/mo, monthly |
| Hostinger | Game Panel 1 | 4 GB / 1 | 50 GB NVMe | $6.99/mo on 24-month prepay, renews $11.99/mo |
| Cloudzy | 2 GB plan | 2 GB / 1 | 60 GB NVMe | $7.48/mo (50% off $14.95) |
| LightNode | Start | 2 GB / 1 high-frequency | 50 GB NVMe | $7.71/mo, hourly billing |
| Liquid Web | Wood | 2 GB / 1 | 60 GB | $11/mo (page updated November 2024) |

FranTech is not the cheapest per gigabyte of RAM. At $5.00 per GB on the 2 GB and 4 GB tiers, $4.75 at 8 GB and $4.53 at 32 GB, it sits above Cloudzy's discounted $3.62 per GB and LightNode's $3.68, and well above Hostinger's prepaid $1.75. What the premium buys is a stated 3.9 GHz+ clock on every core, unmetered bandwidth, disk that scales with the plan, and no multi-year commitment. Payment methods listed for the brand include card, PayPal, crypto and Alipay, which matters to people who would rather not put a two-year charge on a card.

The renewal math is the part worth pinning to the wall. Hostinger's four game panel tiers go from $167.76, $227.76, $335.76 and $671.76 per 24 months on the first term to $287.76, $359.76, $695.76 and $1,199.76 on renewal. That is a 58% to 107% increase depending on tier, applied to a plan you have already built a world on. FranTech's $20 stays $20, which is worth more the longer you keep the server.

👉 [Check the 4 GB and 8 GB slices on FranTech's cart](https://my.frantech.ca/aff.php?aff=7343)

## Stock, refunds, and the fine print

Budget slices sell out. A directory that tracks this provider and checked in October 2026 notes that small plans are frequently out of stock, and lists four locations across two countries, so confirm which location your cart is pointed at before paying. If the 1 GB tier is greyed out on a Tuesday, it may not be on Friday.

On refunds, the pages reviewed for FranTech do not state a money-back window. That is a reason to start monthly rather than annual, and to ask support directly if you plan to pay for a year. The rest of the field is clearer: Cloudzy offers 14 days, no questions asked, plus a 99.95% uptime SLA. LightNode advertises 99.95% uptime with hourly billing, so a failed experiment costs you hours, not a month. MonoVM advertises 99.99%. Hostinger guarantees 99.9% and lets you cancel, though the prepaid term is what it is.

Uptime guarantees on $10 plans are marketing more than insurance. What actually protects you is a backup you can restore and a billing cycle short enough to walk away from.

👉 [Open FranTech's plan list before you commit to a prepay](https://my.frantech.ca/aff.php?aff=7343)

## Who should not rent a VPS for Minecraft

If you want to play tonight with two friends and never open a terminal, a managed game panel is the better purchase. Liquid Web's own setup guide runs eleven steps: SSH in, run `apt update`, install OpenJDK 17, create a directory, upload the jar, start it with `java -Xmx2G -Xms2G -jar server.jar nogui`, edit `eula.txt` to `true`, tune `server.properties`, open port 25565, restart, schedule backups. None of it is hard, and all of it is yours to get wrong at 11pm.

The same logic applies to modpacks. If you want a specific FTB or Create pack running in ten minutes, a panel that installs it for you is worth the prepay and the renewal hike. If you enjoy the server side, want root, and would rather pay monthly, a raw KVM slice is the better fit.

One more case for skipping the cheap tier: a public server with strangers on it. The $3 slice has no DDoS protection listed, and public Minecraft servers attract exactly that kind of attention.

## Picking your slice

Match the plan to the player count, not to the core count. Under ten friends on vanilla, the $10 2 GB slice is enough and anything more is waste. Ten to twenty on Forge or Fabric, take the $20 4 GB slice and keep the 80 GB for world growth. Twenty-plus on a heavy modpack, or a proxy with multiple backends, start at the $38 8 GB tier where the second core appears.

Before you pay, confirm two things: how you will be billed and what the price becomes after any introductory term, and whether there is a refund window if the network or the clock speed disappoints you. Everything else, including which mod loader you install, can change later.

👉 [Start with FranTech's 2 GB or 4 GB slice](https://my.frantech.ca/aff.php?aff=7343)
