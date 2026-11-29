# CPU, NVIDIA GPU and SSD Buying Guide for Cyber Monday 2026

Compare hourly and monthly NVIDIA GPU rental with buying hardware. Includes US component price references and the specs that affect the total cost. Sources reviewed November 30, 2026. USD before tax, shipping and optional services.

## NVIDIA GPU rental rates

| GPU | VRAM | Runpod hourly | VPS Mart monthly | Runpod at 80 h | Runpod at 480 h | Equal compute price |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GeForce RTX 5090 | 32 GB | $1.39/h | $419.00/mo | $111.20 | $667.20 | ~301.4 h/mo |
| RTX PRO 6000 | 96 GB | $2.69/h | $649.00/mo | $215.20 | $1291.20 | ~241.3 h/mo |

Equal-price hours are monthly price divided by hourly price. These public rates imply lower compute charges for hourly rental at 80 hours and lower monthly rates at 480 hours. These are rate comparisons, with CPU, host RAM, datacenter location, persistent storage, egress, tax, and queue or startup time still to account for. Check inventory, billing step size and how the provider allocates the GPU. [Runpod GPU pricing](https://www.runpod.io/pricing) · [VPS Mart GPU pricing](https://www.vps-mart.com/pricing)

- **VRAM and allocation.** Measure VRAM at your expected context length or batch size. A 24 GB or 48 GB PRO 6000 MIG partition has a smaller allocation than the 96 GB listing. Runpod lists those profiles separately. Confirm whether you get a full card, a partition or time-shared access. [Runpod GPU pricing](https://www.runpod.io/pricing)
- **Compare completed work.** For training, divide the cost by completed runs or samples processed. For inference, compare dollars per million output tokens at the same model, precision and latency target. Check the CUDA and driver versions, measurable throughput, and whether storage persists after compute shuts down.

## US hardware price references

These listings give a price check for three common components. Cyber Monday campaign pricing was unverified for these items. Check model numbers, seller, inventory, shipping, return terms and warranty before purchase.

| Component | Listing | Price displayed | Pricing or stock note | Check before buying |
| --- | --- | ---: | --- | --- |
| CPU | [AMD Ryzen 7 9800X3D](https://www.bestbuy.com/product/amd-ryzen-7-9800x3d-8-core-16-thread-4-7-ghz-5-2-ghz-max-boost-socket-am5-pci-express-5-0-unlocked-desktop-processor-silver/12122512) | $463.99 | $15.01 below displayed comparable value. Campaign label unverified. | 8 cores / 16 threads, AM5. Include board, cooler, RAM and any bundle in the budget. |
| GPU | [NVIDIA GeForce RTX 5090 Founders Edition](https://www.bestbuy.com/product/nvidia-geforce-rtx-5090-32gb-founders-edition/6614151) | $1999.99 | Sold out in the reviewed listing. Stock reference. | 32 GB GDDR7. Check case clearance, PSU and connector requirements. |
| SSD | [Samsung 990 PRO 2 TB](https://www.bestbuy.com/product/samsung-990-pro-2tb-internal-ssd-pcle-gen-4x4-nvme/6523595) | $389.99 | Low end of the displayed listing range. Verify seller and checkout total. | PCIe 4.0 NVMe, $195/TB at the displayed low end, 1,200 TBW warranty limit. |

Samsung lists a five-year or 1,200 TBW limited warranty for the 2 TB 990 PRO, whichever comes first. For frequent VM or database writes, check sustained speeds after cache exhaustion, data-center power-loss protection, and backup requirements. [Samsung SSD warranty](https://semiconductor.samsung.com/consumer-storage/support/warranty/)

## Rent or build

For ownership, add the GPU, CPU, motherboard, RAM, SSD, PSU and chassis. Subtract estimated resale, divide by the planned months of use, then add electricity, connectivity or colocation, and maintenance. Estimate energy cost from measured wall draw in kilowatts times hours times your electricity rate, including idle time for an always-on system. For cloud, count billable compute plus storage, egress and any idle charges. Compare both at the same workload and availability target.

The listed $1,999.99 RTX 5090 card alone costs roughly $83.33/mo spread over 24 months before resale, but the listing showed sold out. The actual ownership comparison needs a purchasable price for the exact card and the total system cost.

For CPU-heavy work, compare single-thread speed, sustained all-core throughput, memory bandwidth, ECC requirements and total platform cost. A desktop Ryzen listing provides a component price reference. For a Ryzen or EPYC VPS, check the VM's allocation and test sustained performance on the node.

See the [Linux VPS comparison](VPS-COMPARISON.md) and the [comparison dataset](comparisons.json).
