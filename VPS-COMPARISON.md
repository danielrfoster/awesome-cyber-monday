# Linux VPS Comparison for Cyber Monday 2026

Compare six 8 GB Linux plans across GreenCloud, Hostinger, InterServer, RackVector, and VPS Mart. The tables cover upfront cost, renewal, vCPU, SSD, bandwidth, and dedicated IP. Prices in USD. Sources reviewed November 30, 2026. Check the vendor for current price, availability, and location.

## Campaign and stock status

| Provider | Status in reviewed source | What to check |
| --- | --- | --- |
| GreenCloud | GreenCloud said it would skip Black Friday and called its October 26–31 birthday sale its only major promo of the season. A separate Cyber Monday campaign could not be verified. Both NYC catalog plans below showed zero stock. | Catalog prices are restock references. Both plans exclude money-back refunds. [Provider announcement](https://lowendtalk.com/discussion/222534/greencloud-is-turning-13-exclusive-deals-giveaways-quizzes-games/p100) |
| Hostinger | Published Black Friday and Cyber Week campaign. | US-facing KVM 2 price is $210.96 for 24 months, then $359.76 for the next 24 months at the published renewal. [Campaign](https://www.hostinger.com/black-friday-vps-deals) |
| InterServer | Standard monthly VPS pricing. A separate Cyber Monday price could not be verified on the reviewed VPS page. | Check location, current public IP allocation, and backup options. [VPS plans](https://www.interserver.net/vps/) |
| RackVector ★ | Published Black Friday and Cyber Monday campaign with base pricing. | Campaign lists Dec 4, 2026 at 12:42 UTC as the end. At the observed checkout, the 8 GB tier was $249 for 36 months in Singapore and Tokyo IIJ ($6.92/mo). Public renewal pricing was unlisted. [Campaign](https://rackvector.com/black-friday-cyber-monday-2026) |
| VPS Mart | Advertised multi-year discount with no Cyber Monday deadline shown on the reviewed page. | $4.55/mo is the 36-month display rate. Check the invoice total and renewal. The crossed-out $12.99 is the reference price on the page. [Linux VPS plans](https://www.vps-mart.com/linux-vps) |

★ This directory is maintained by Daniel Foster. RackVector is a disclosed affiliated vendor.

## 8 GB plan specifications

| Provider and plan | Location or price region | CPU allocation | Storage | Transfer and port | Included IP | Backup or snapshot |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [GreenCloud · EPYCNYC-3](https://greencloudvps.com/billing/store/premium-kvm-sale) | Staten Island, NY | 4 AMD EPYC Milan | 60 GB NVMe RAID-10 | 8 TB/mo, 10 Gbps | 1 IPv4 + /64 | 1 backup or snapshot slot |
| [GreenCloud · BudgetKVMNYC-3](https://greencloudvps.com/billing/store/budget-kvm-sale) | Staten Island, NY | 4 AMD EPYC Rome | 60 GB NVMe RAID-10 | 8 TB/mo, 10 Gbps | 1 IPv4 + /64 | 1 backup or snapshot slot |
| [Hostinger · KVM 2](https://www.hostinger.com/black-friday-vps-deals) | US-facing pricing | 2 AMD EPYC, generation unlisted | 100 GB NVMe | 8 TB/mo, 1 Gbps | 1 IPv4 + 1 IPv6 | Weekly backups and manual snapshots |
| [InterServer · Linux VPS, 4 slices](https://www.interserver.net/vps/) | US listing | 2 vCPU | 160 GB SSD | 8 TB/mo, 10 Gbps shared | Static public IP, family unlisted | Unlisted in source |
| [RackVector ★ · BFCM-8G base](https://rackvector.com/black-friday-cyber-monday-2026) | Base price, location-dependent | 4 vCPU | 60 GB NVMe | Location-dependent | 1 dedicated IPv4 | Unlisted in source |
| [VPS Mart · Basic Linux VPS](https://www.vps-mart.com/linux-vps) | USA | 4 vCPU | 140 GB SSD | Unmetered, 200 Mbps | 1 dedicated IPv4 | Once per 4 weeks |

The CPU column shows published allocations. GreenCloud identifies the Rome or Milan family by plan. InterServer's 4-slice tier publishes two cores. Hostinger publishes two EPYC vCPUs and documents sustained CPU credit limits and a 300 MB/s disk I/O limit. The RackVector and VPS Mart listings reviewed do not establish a CPU family. [Hostinger plan limits](https://www.hostinger.com/support/6976044-parameters-and-limits-of-hosting-plans-in-hostinger/)

## Cash paid after 3, 6, 12, 24 and 36 months

The total counts each full term needed to cover the requested horizon. A 36-month plan charges its full upfront amount even if you only need three months. Calculations assume unchanged pricing in the absence of an explicit renewal rate. Hostinger's 36-month horizon includes its full second 24-month invoice. The GreenCloud rows model restock pricing. Estimated prices marked `~` multiply the advertised monthly equivalent by the term. Totals exclude taxes and add-ons.

| 8 GB plan | Term | First payment | First term per mo | 3 mo | 6 mo | 12 mo | 24 mo | 36 mo |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GreenCloud · EPYCNYC-3 | 3 mo | $20.00 | $6.67 | $20.00 | $40.00 | $80.00 | $160.00 | $240.00 |
| GreenCloud · BudgetKVMNYC-3 | 12 mo | $45.00 | $3.75 | $45.00 | $45.00 | $45.00 | $90.00 | $135.00 |
| Hostinger · KVM 2 | 24 mo | $210.96 | $8.79 | $210.96 | $210.96 | $210.96 | $210.96 | $570.72 |
| InterServer · Linux VPS, 4 slices | 1 mo | $12.00 | $12.00 | $36.00 | $72.00 | $144.00 | $288.00 | $432.00 |
| RackVector ★ · BFCM-8G base | 1 mo | $11.99 | $11.99 | $35.97 | $71.94 | $143.88 | $287.76 | $431.64 |
| RackVector ★ · BFCM-8G base | 12 mo | $79.00 | $6.58 | $79.00 | $79.00 | $79.00 | $158.00 | $237.00 |
| RackVector ★ · BFCM-8G base | 36 mo | $159.00 | $4.42 | $159.00 | $159.00 | $159.00 | $159.00 | $159.00 |
| VPS Mart · Basic Linux VPS | 36 mo | ~$163.80 | $4.55 | ~$163.80 | ~$163.80 | ~$163.80 | ~$163.80 | ~$163.80 |

- **Short deployment.** InterServer costs $36 for three months with no long prepayment. RackVector's base monthly price models $35.97 over the same period. Compare the actual node and location.
- **New York on a budget.** GreenCloud's quarterly listing has a $20 first invoice, and its annual listing models $135 over three years. Both example plans were sold out when reviewed.
- **Three-year deployment.** RackVector's $159 base quote and VPS Mart's estimated $163.80 are $4.80 apart. VPS Mart lists more disk space and an unmetered 200 Mbps port. RackVector lists NVMe and a location-dependent bandwidth allowance. Regional pricing can change the ordering.
- **Known renewal.** Hostinger lists a $359.76 renewal payment for months 25–48. Compare the full renewal invoice against the cost of migrating at month 24.

## Dedicated IPv4, shared IPv4 and IPv6

| Requirement | What to verify |
| --- | --- |
| Public SSH, VPN or game server | Confirm inbound TCP and UDP ports and any provider restrictions. Shared IPv4 often uses NAT, so ask which ports you can forward. |
| Stable IP allowlists | Confirm the IP stays assigned through reboots, reinstallations and migrations. A static address describes stability. A dedicated address describes who shares it. |
| Public IPv6 | Check routed prefix size, usable addressing and IPv4-only clients. A routed /64 and a single IPv6 address support different deployment needs. |
| Mail or IP reputation | Check reverse DNS controls, outbound SMTP policy and IP reputation. A dedicated IPv4 alone does not guarantee mail delivery. |
| Extra dedicated IPv4 | VPS Mart publishes $2/month per additional dedicated IP, subject to plan limits and justification. Its 4 GB Express Linux tier includes shared IPv4, while Basic 8 GB includes dedicated IPv4. A three-year recurring IP fee of $2/month adds $72. [VPS Mart add-ons](https://www.vps-mart.com/pricing) |

## What to test before a long commitment

| Dimension | Comparable test |
| --- | --- |
| CPU | Check the exact CPU model, shared or pinned vCPUs, CPU credit rules, and sustained throughput and steal time on your own workload at peak hours. |
| SSD | Compare usable space, random 4 KiB IOPS and p95 latency at the same queue depth, then check throttling and the restore workflow. The SSD and NVMe labels alone do not establish these results. |
| Network | Test round-trip time, jitter and packet loss from your users' networks. Check port speed, data allowance, overage policy and throughput separately. |
| Backups | Check snapshot frequency, off-node retention, who can trigger restores, and whether backups survive VM cancellation. |

See the [CPU, NVIDIA GPU and SSD guide](HARDWARE-COMPARISON.md) and the [comparison dataset](comparisons.json).
