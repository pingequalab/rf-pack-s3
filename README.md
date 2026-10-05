<div align="center">

<img src="https://www.pingequa.com/cdn/shop/files/16.jpg?v=1773888499&width=1946" alt="RF PACK S3 for M5Stack StickS3 — Dual-Band Sub-GHz and 2.4GHz RF Module by PINGEQUA" width="720"/>

# RF PACK S3 for M5Stack StickS3

**Dual-Band RF Expansion Module — Sub-GHz (CC1101) + 2.4GHz (nRF24L01)**

[![Firmware](https://img.shields.io/badge/Firmware-Bruce%20v1.14%2B-brightgreen)](https://bruce.computer/flasher)
[![Frequency](https://img.shields.io/badge/Frequency-433MHz%20%7C%202.4GHz-blue)](#technical-specifications)
[![Chipsets](https://img.shields.io/badge/Chipsets-CC1101%20%7C%20nRF24L01-orange)](#technical-specifications)
[![Buy](https://img.shields.io/badge/Buy-PINGEQUA%20Store-red)](https://www.pingequa.com/products/m5stack-stick-s3-rf-pack-s3-v1-black?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme)

**[➡ Buy Now — $28.99 USD](https://www.pingequa.com/products/m5stack-stick-s3-rf-pack-s3-v1-black?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme)**  |  **[Support & Setup Guide](https://www.pingequa.com/pages/m5stack-stick-s3-rf-pack-s3-v1-module-support?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme)**  |  **[YouTube @PINGEQUA](https://www.youtube.com/@PINGEQUA)**

</div>

---

## Overview

The **RF PACK S3** is a plug-and-play dual-band RF expansion board engineered specifically for the **M5Stack StickS3**. It combines a **CC1101** (Sub-GHz / 433MHz) and an **nRF24L01** (2.4GHz) into a single compact form factor, with hardware-level mutual-exclusion logic for seamless band switching — no physical toggles required.

Designed for compatibility with **Bruce firmware**, the RF PACK S3 enables a wide range of RF research and educational workflows including Sub-GHz signal analysis, 2.4GHz device interaction, and spectrum scanning — all from the palm of your hand.

> Built by [PINGEQUA](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=rf-pack-s3-readme) — *Precision Gear for Hackers.*

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Dual-Band RF** | CC1101 (Sub-GHz / 433MHz) + nRF24L01 (2.4GHz) on one board |
| **Hardware Auto-Switching** | Mutual-exclusion circuitry — no manual toggling between chipsets |
| **Bruce Firmware Ready** | Optimized for Bruce v1.14+; CC1101 & NRF24 both natively supported |
| **Stable Power Rail** | ME6211 500mA LDO + 100µF Tantalum cap for clean RF transmissions |
| **Plug-and-Play** | Attaches directly to M5Stack StickS3 — no soldering required |
| **Compact Form Factor** | Matches the StickS3 footprint precisely |

---

## Technical Specifications

| Parameter | CC1101 | nRF24L01 |
|-----------|--------|----------|
| **Frequency** | Sub-GHz (315 / 433 / 868 / 915 MHz) | 2.400 – 2.525 GHz |
| **Protocol** | FSK / OOK / ASK | Enhanced ShockBurst |
| **Use Cases** | Signal capture, replay, Sub-GHz analysis | Mousejacking, 2.4GHz sniffing, spectrum |
| **Configuration** | Menu → RF → CONFIG → RF MODULE → CC1101 | No config required — activate and go |

| Component | Spec |
|-----------|------|
| **LDO Regulator** | ME6211, 500mA |
| **Filtering** | 100µF Tantalum capacitor |
| **Switching Logic** | Hardware-level mutual exclusion |
| **Host Device** | M5Stack StickS3 |
| **Required Firmware** | Bruce v1.14 or later |

---

## Compatibility

| Device | Status |
|--------|--------|
| M5Stack StickS3 | ✅ Fully supported |
| Bruce Firmware v1.14+ | ✅ Required (do NOT use v1.12 or v1.13) |
| Bruce Firmware v1.12 / v1.13 | ❌ SPI + power patches missing — CC1101 NOT FOUND error |
| Marauder Firmware | ✅ Compatible |

---

## Quick Start

### Step 1 — Flash Bruce Firmware

Flash the latest Bruce firmware (v1.14+) to your M5Stack StickS3 before attaching the RF board.

> ⚠️ **Do NOT use Bruce v1.12 or v1.13.** Only v1.14+ includes the required SPI and power patches. Without them you will see a `CC1101 NOT FOUND` error.

Flash at: **[bruce.computer/flasher](https://bruce.computer/flasher)**

### Step 2 — Attach the RF Board

Plug the RF PACK S3 directly into the expansion header of your M5Stack StickS3. No soldering required.

### Step 3 — Configure Modules

**CC1101 (433MHz / Sub-GHz):**
```
Menu → RF → CONFIG → RF MODULE → CC1101 (legacy)
```

**nRF24L01 (2.4GHz):**
```
No configuration needed — activate the nRF24 module and it's operational immediately.
```

---

## Product Gallery

<div align="center">

| | | |
|---|---|---|
| <img src="https://www.pingequa.com/cdn/shop/files/16.jpg?v=1773888499&width=800" width="220" alt="RF PACK S3 front view"/> | <img src="https://www.pingequa.com/cdn/shop/files/2_9dfc0b73-0aeb-4d32-83e1-698d1aa7982d.jpg?v=1773888567&width=800" width="220" alt="RF PACK S3 installed on M5Stack StickS3"/> | <img src="https://www.pingequa.com/cdn/shop/files/7_82aa04b7-d4aa-4e99-b40f-7f88be9b0e7f.jpg?v=1773888567&width=800" width="220" alt="RF PACK S3 side view"/> |
| <img src="https://www.pingequa.com/cdn/shop/files/17.jpg?v=1773888567&width=800" width="220" alt="RF PACK S3 circuit detail"/> | <img src="https://www.pingequa.com/cdn/shop/files/14_7c2e19a7-ae2b-409f-891a-c2618c8ead23.jpg?v=1773888567&width=800" width="220" alt="RF PACK S3 with StickS3 in hand"/> | <img src="https://www.pingequa.com/cdn/shop/files/18.jpg?v=1773888567&width=800" width="220" alt="RF PACK S3 packaging"/> |

</div>

---

## Documentation

| Resource | Link |
|----------|------|
| Setup & Troubleshooting Guide | [PINGEQUA Support Page](https://www.pingequa.com/pages/m5stack-stick-s3-rf-pack-s3-v1-module-support?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme) |
| Setup Guide (Wiki) | [Setup Guide](../../wiki/Setup-Guide) |
| Firmware Guide (Wiki) | [Firmware Guide](../../wiki/Firmware-Guide) |
| Troubleshooting (Wiki) | [Troubleshooting](../../wiki/Troubleshooting) |
| FAQ (Wiki) | [FAQ](../../wiki/FAQ) |
| Bruce Firmware Flasher | [bruce.computer/flasher](https://bruce.computer/flasher) |
| Bruce Wiki | [github.com/pr3y/Bruce/wiki](https://github.com/pr3y/Bruce/wiki/) |
| PINGEQUA Wiki | [pingequa.com/pages/wiki](https://www.pingequa.com/pages/wiki?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme) |

---

## Related Products from PINGEQUA

> [PINGEQUA](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=rf-pack-s3-readme) builds precision RF hardware for security researchers, hackers, and makers.

| Product | Description |
|---------|-------------|
| [Hydra RF 424 Cap](https://www.pingequa.com/pages/wiki?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme) | CC1101 + NRF24 for M5Stack Cardputer |
| [SWITCHBLADE RF 3-in-1](https://www.pingequa.com/pages/wiki?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme) | NRF24 (PA/LNA) + CC1101 for Flipper Zero |
| [NRF24 & CC1101 2-in-1](https://www.pingequa.com/pages/wiki?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme) | Dual-band module for Flipper Zero |
| [BW16 Devboard](https://www.pingequa.com/pages/wiki?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme) | Dual-band WiFi (2.4GHz + 5GHz) for Flipper Zero |

---

## Disclaimer

This product is intended for **educational and authorized research purposes only**. Users bear full legal responsibility for their actions. Always obtain explicit permission from network or device owners before conducting any testing. PINGEQUA does not condone unauthorized use.

---

<div align="center">

**[Buy RF PACK S3 — $28.99 USD](https://www.pingequa.com/products/m5stack-stick-s3-rf-pack-s3-v1-black?utm_source=github&utm_medium=referral&utm_campaign=s3-rfpack&utm_content=rf-pack-s3-readme)**

Made with precision by [PINGEQUA](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=rf-pack-s3-readme) · [@PINGEQUA on YouTube](https://www.youtube.com/@PINGEQUA)

</div>
