# Chinese-Domestic vs. Global Smart Hardware Database

Open structured dataset mapping **79 Chinese flagship smart-hardware models** to their international retail equivalents — covering **app/DNS region-lock enforcement**, **100V/120V/230V voltage & plug hardware differences**, **regional certifications (CCC vs. UL/FCC/CE/PSE/TELEC)**, and **domestic release lead times**.

> **Need to calculate landed import costs (tariffs, VAT, heavy-battery freight & step-up transformers) vs. local warranty, or read 6-month domestic failure logs in your language?**
> Use the interactive engine at **[CNvsGlobal.com](https://cnvsglobal.com/)** — available in 7 markets:
> [English (US/Global)](https://cnvsglobal.com/) · [German (DACH / 19% EUSt)](https://cnvsglobal.com/de/) · [Japanese (100V / PSE / TELEC)](https://cnvsglobal.com/ja/) · [Finnish (FI / 25.5% ALV)](https://cnvsglobal.com/fi/) · [Swedish (SE / 25% moms)](https://cnvsglobal.com/sv/) · [Dutch (NL / 21% BTW)](https://cnvsglobal.com/nl/) · [French (FR / 20% TVA)](https://cnvsglobal.com/fr/)

## Dataset Files

| File | Description |
|---|---|
| [`cn-vs-global-models.json`](./cn-vs-global-models.json) | Full structured JSON for all 79 audited models (SKU aliases, region-lock mechanism, voltage, certifications, reliability scores, detail URLs) |
| [`models-comparison.csv`](./models-comparison.csv) | Flat spreadsheet-ready CSV for filtering in Excel, Google Sheets, DuckDB, or pandas |

## Region-Lock Risk Legend

- **`HARD LOCK` (`red`)**: Server-side IP geo-block, mandatory mainland China `+86` phone verification, or SN-bound app lockdown (e.g., mainland Roborock / Dreame / Narwal / Ecovacs robot vacuums used outside China).
- **`WORKAROUND` (`amber`)**: Cloud app region-locked, but usable via offline/LAN-Only Mode or local firmware profile (e.g., Bambu Lab China-domestic printers running LAN-Only Mode — see [Bambu Lab LAN-Only Guide](https://cnvsglobal.com/guides/bambu-lab-china-version-lan-only-mode-complete-guide/)).
- **`UNLOCKED` (`green`)**: No app geo-block, though AC voltage (220V/50Hz vs. 120V/60Hz or 100V), plug type, warranty coverage, or lithium-battery shipping rules still apply.

## Engineering Guides & Category Hubs

- [Robot Vacuums](https://cnvsglobal.com/robot-vacuums/) · [3D Printers & Lasers](https://cnvsglobal.com/3d-printers-lasers/) · [Robotic Mowers](https://cnvsglobal.com/robotic-mowers/) · [Cordless Pool Cleaners](https://cnvsglobal.com/pool-cleaners/) · [Power Stations, Balcony Solar & Cameras](https://cnvsglobal.com/power-stations-cameras/) · [No-Subscription Security Cameras](https://cnvsglobal.com/security-cameras/) · [Parts & Consumables Compatibility Hub](https://cnvsglobal.com/parts-compatibility/)
- [Why Chinese Robot Vacuums Are Region-Locked (DNS & App Geo-Blocks Explained)](https://cnvsglobal.com/guides/why-chinese-robot-vacuums-are-region-locked-dns-explained/)
- [220V Chinese Appliances in 110V USA: Step-Up Transformer Risks](https://cnvsglobal.com/guides/220v-chinese-appliances-in-110v-usa-step-up-transformer-risks/)
- [DJI Care Refresh & Warranty: China vs. US/EU Rules](https://cnvsglobal.com/guides/dji-care-refresh-and-warranty-china-vs-us-eu-rules/)
- [EcoFlow Battery Jump & BMS Recalibration Guide](https://cnvsglobal.com/guides/ecoflow-battery-jump-bms-recalibration-guide/)

## Model Quick Reference (79 Models)

### Robot Vacuums (21 Models) — [Category Hub](https://cnvsglobal.com/robot-vacuums/)

| Global Model | Chinese Domestic SKU | Region Lock | Voltage (CN → Global) | Detail |
|---|---|---|---|---|
| **Roborock Saros 10** | `Roborock G30` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (Heated Wash Dock ~1,200W peak) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-saros-10-vs-g30/) |
| **Roborock Saros 10R** | `Roborock G20S Ultra/G30S` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (Heated Multifunctional Dock ~1,200W) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-saros-10r-vs-g20s-ultra/) |
| **Roborock Saros Z70** | `Roborock G30 Space` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (Heated Wash Dock ~1,200W) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-saros-z70-vs-g30-space/) |
| **Roborock Qrevo Curv** | `Roborock P20 Pro` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (Heated Dome Dock ~1,150W) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-qrevo-curv-vs-p20-pro/) |
| **Roborock Qrevo Edge** | `Roborock P20 Pro Standard Dock` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (~1,150W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-qrevo-edge-vs-p20-pro/) |
| **Roborock Qrevo Slim** | `Roborock V20` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (~1,050W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-qrevo-slim-vs-v20/) |
| **Roborock Qrevo Master** | `Roborock P10S Pro` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (~1,050W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-qrevo-master-vs-p10s-pro/) |
| **Roborock S8 MaxV Ultra** | `Roborock G20S` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (~1,100W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-s8-maxv-ultra-vs-g20s/) |
| **Dreame X50 Ultra** | `Dreame X50/X50 Pro` | `HARD LOCK` Hard Cloud/IP/Silent Lockout | 220V/50Hz (~1,150W heated wash dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/dreame-x50-ultra-chinese-version-region-lock/) |
| **Dreame X40 Ultra** | `Dreame X40/S40` | `HARD LOCK` Hard Cloud/IP/Silent Lockout | 220V/50Hz (~1,100W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/dreame-x40-ultra-vs-s40-reliability/) |
| **Dreame L40 Ultra** | `Dreame S30 Pro Ultra` | `HARD LOCK` Hard Cloud/IP/Silent Lockout | 220V/50Hz (~1,050W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/dreame-l40-ultra-vs-s30-pro-ultra/) |
| **Dreame L10s Pro Ultra Heat** | `Dreame S10 Pro Ultra` | `HARD LOCK` Hard Cloud/IP Region Lock | 220V/50Hz (~1,000W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/dreame-l10s-pro-ultra-vs-s10-pro-ultra/) |
| **Narwal Freo Z Ultra** | `Narwal Xiaoyao 001` | `HARD LOCK` Hard Cloud/+86 App Lock | 220V/50Hz (~1,100W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/narwal-freo-z-ultra-vs-xiaoyao-001/) |
| **Narwal Freo X Ultra** | `Narwal J4` | `HARD LOCK` Hard Cloud/+86 App Lock | 220V/50Hz (~350W–500W dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/narwal-freo-x-ultra-vs-j4/) |
| **Ecovacs Deebot X8 Pro Omni** | `Ecovacs Deebot X8 Pro Plus` | `HARD LOCK` Hard Cloud/+86/Mandarin-Only YIKO | 220V/50Hz (~1,150W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/ecovacs-deebot-x8-pro-omni-roller-issues/) |
| **Ecovacs Deebot T50 Pro Omni** | `Ecovacs Deebot T50 Pro` | `HARD LOCK` Hard Cloud/+86/Mandarin-Only YIKO | 220V/50Hz (~1,100W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/ecovacs-deebot-t50-pro-omni-vs-t50-pro/) |
| **Ecovacs Deebot T30S Pro** | `Ecovacs Deebot T30 Pro` | `HARD LOCK` Hard Cloud/+86/Mandarin-Only YIKO | 220V/50Hz (~1,050W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/ecovacs-deebot-t30s-pro-vs-t30-pro/) |
| **Ecovacs Deebot X2 Omni** | `Ecovacs Deebot X2` | `HARD LOCK` Hard Cloud/+86/Mandarin-Only YIKO | 220V/50Hz (~1,050W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/ecovacs-deebot-x2-omni-reliability-issues/) |
| **Mova P50 Pro Ultra** | `Mova P50 Pro Ultra/Dreame Sub-Brand Line (Mova P50 Pro Ultra)` | `HARD LOCK` Hard Cloud/Regional App Lock | 220V/50Hz (~1,100W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/mova-p50-pro-ultra-vs-dreame-l40-ultra/) |
| **Roborock Qrevo Pro** | `Roborock P10 Pro` | `HARD LOCK` Hard Cloud/IP/+86 Region Lock | 220V/50Hz (~1,000W heated dock) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/roborock-qrevo-pro-vs-p10-pro/) |
| **Narwal Flow** | `Narwal Xiaoyao 002/002 Max` | `HARD LOCK` Hard Cloud/+86 App Lock | 220V/50Hz (heated hot-water dock + hot-air dryer) → 100–120V/60Hz (US/CA) or 220–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/narwal-flow-vs-xiaoyao-002-track-mop/) |

### 3D Printers & Lasers (11 Models) — [Category Hub](https://cnvsglobal.com/3d-printers-lasers/)

| Global Model | Chinese Domestic SKU | Region Lock | Voltage (CN → Global) | Detail |
|---|---|---|---|---|
| **Bambu Lab H2D** | `Bambu Lab H2D` | `YELLOW` LAN-Only Offline Mode (Hard Cloud/+86 Lock) | 220V/50Hz (Heated Bed + Active Chamber Heater ~1,300W–1,800W peak) → 100–120V/60Hz (US/CA) or 200–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/bambu-lab-h2d-china-version-region-lock/) |
| **Bambu Lab X1-Carbon (X1C)** | `Bambu Lab X1-Carbon` | `YELLOW` LAN-Only Offline Mode (Hard Cloud/+86 Lock) | 100–240V/50–60Hz Switching PSU (220V heated bed circuit ~1,000W; slower heat-up at 110V) → 100–240V/50–60Hz (~350W bed at 110V/~1,000W bed at 220V) | [Audit](https://cnvsglobal.com/model/bambu-lab-x1c-china-version-lan-mode/) |
| **Bambu Lab P1S** | `Bambu Lab P1S` | `YELLOW` LAN-Only Offline Mode (Hard Cloud/+86 Lock) | 100–240V/50–60Hz (~1,000W at 220V/~350W at 110V) → 100–240V/50–60Hz Universal Input | [Audit](https://cnvsglobal.com/model/bambu-lab-p1s-china-version-lan-mode/) |
| **Bambu Lab A1** | `Bambu Lab A1` | `YELLOW` LAN-Only Offline Mode (Hard Cloud/+86 Lock) | 100–240V/50–60Hz (~1,300W at 220V/~350W at 110V) → 100–240V/50–60Hz Universal Input | [Audit](https://cnvsglobal.com/model/bambu-lab-a1-china-vs-global-lan-mode/) |
| **Bambu Lab A1 Mini** | `Bambu Lab A1 Mini` | `YELLOW` LAN-Only Offline Mode (Hard Cloud/+86 Lock) | 100–240V/50–60Hz (~150W max) → 100–240V/50–60Hz Universal Input | [Audit](https://cnvsglobal.com/model/bambu-lab-a1-mini-china-vs-global-reliability/) |
| **Creality K2 Plus Combo** | `Creality K2 Plus` | `UNLOCKED` Unlocked (Open Klipper — Freight & QA Risk) | 100–240V/50–60Hz (~1,200W peak with active chamber heater) → 100–240V/50–60Hz Universal Input (1,200W max) | [Audit](https://cnvsglobal.com/model/creality-k2-plus-common-issues-reliability/) |
| **Creality K1 Max** | `Creality K1 Max` | `UNLOCKED` Unlocked (Open Klipper — Warranty Only) | 100–240V/50–60Hz (~1,000W; check voltage selector switch on early units) → 100–240V/50–60Hz (~1,000W) | [Audit](https://cnvsglobal.com/model/creality-k1-max-china-vs-global-reliability/) |
| **Anycubic Kobra S1 Combo** | `Anycubic Kobra S1` | `UNLOCKED` Unlocked (LAN Mode + Global Firmware) | 100–240V/50–60Hz (~1,000W printer + ~200W ACE Pro dryer) → 100–240V/50–60Hz Universal Input | [Audit](https://cnvsglobal.com/model/anycubic-kobra-s1-combo-reliability/) |
| **xTool P2S (55W CO2 Laser)** | `xTool P2S (xTool P2S 55W)` | `UNLOCKED` Unlocked Software — Severe FDA/Freight Warranty Trap | 220V/50Hz (~700W peak CO2 PSU + air pump + exhaust) → 110V–120V/60Hz (US/CA) or 220V–240V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/xtool-p2s-china-import-warranty-fda/) |
| **xTool S1 (20W/40W Enclosed Diode Laser)** | `xTool S1` | `UNLOCKED` Unlocked Software — FDA & Heavy Freight Warranty Trap | 100–240V/50–60Hz External DC Power Brick (~240W) → 100–240V/50–60Hz Universal Brick | [Audit](https://cnvsglobal.com/model/xtool-s1-china-import-warranty-fda/) |
| **xTool F1 Ultra (20W Fiber + 20W Diode)** | `xTool F1 Ultra` | `UNLOCKED` Unlocked Software — High-Value Warranty & FDA Trap | 100–240V/50–60Hz External DC PSU (~240W) → 100–240V/50–60Hz Universal PSU | [Audit](https://cnvsglobal.com/model/xtool-f1-ultra-china-import-fda-warranty/) |

### RTK & LiDAR Robotic Mowers (8 Models) — [Category Hub](https://cnvsglobal.com/robotic-mowers/)

| Global Model | Chinese Domestic SKU | Region Lock | Voltage (CN → Global) | Detail |
|---|---|---|---|---|
| **Mammotion LUBA 2 AWD (3000/5000/10000)** | `Mammotion LUBA 2 AWD` | `UNLOCKED` Unlocked Global Product — Regional Frequency/Warranty Risk | 100–240V/50–60Hz Waterproof Outdoor Power Adapter → 100–240V/50–60Hz Universal Outdoor Adapter | [Audit](https://cnvsglobal.com/model/mammotion-luba-2-awd-rtk-signal-issues/) |
| **Mammotion YUKA (1500/2000 + Sweeper Kit)** | `Mammotion YUKA` | `UNLOCKED` Unlocked Global Product — Regional RF & Heavy Freight Risk | 100–240V/50–60Hz Outdoor Adapter → 100–240V/50–60Hz Universal Outdoor Adapter | [Audit](https://cnvsglobal.com/model/mammotion-yuka-sweeper-mower-reliability/) |
| **Dreame Roboticmower A1 (Pro)** | `Dreame A1` | `YELLOW` Regional Server/App Lock + Strict Local Warranty | 100–240V/50–60Hz Outdoor Power Supply → 100–240V/50–60Hz Universal Outdoor Power Supply | [Audit](https://cnvsglobal.com/model/dreame-a1-robotic-mower-lidar-reliability/) |
| **Dreame Roboticmower A2** | `Dreame A2` | `YELLOW` Regional Server/App Lock + Strict Local Warranty | 100–240V/50–60Hz Outdoor PSU → 100–240V/50–60Hz Universal Outdoor PSU | [Audit](https://cnvsglobal.com/model/dreame-a2-robotic-mower-lidar-ai-reliability/) |
| **Segway Navimow i105N/i110N** | `Segway Navimow i105N` | `YELLOW` Regional Cellular/App Binding + Local Warranty | 100–240V/50–60Hz Outdoor PSU → 100–240V/50–60Hz Universal Outdoor PSU | [Audit](https://cnvsglobal.com/model/segway-navimow-i105n-long-term-issues/) |
| **Segway Navimow X3 Series (X315/X330/X350)** | `Segway Navimow X3` | `YELLOW` Dealer-Channel/Regional Cellular Lock | 100–240V/50–60Hz High-Speed Outdoor Charger → 100–240V/50–60Hz Universal Outdoor Charger | [Audit](https://cnvsglobal.com/model/segway-navimow-x3-reliability-rtk/) |
| **Ecovacs GOAT G1 (800/1600/2000)** | `Ecovacs GOAT G1` | `HARD LOCK` Hard Cloud/Regional ECOVACS HOME Lock | 100–240V/50–60Hz Outdoor Charger → 100–240V/50–60Hz Outdoor Charger | [Audit](https://cnvsglobal.com/model/ecovacs-goat-g1-beacon-navigation-issues/) |
| **Mammotion LUBA mini 2 AWD (1000/1500)** | `—` | `UNLOCKED` Export-Only — Regional 4G/NetRTK Service & Warranty Risk | 100–240V/50–60Hz outdoor power adapter (regional plug) → 100–240V/50–60Hz outdoor power adapter | [Audit](https://cnvsglobal.com/model/mammotion-luba-mini-2-awd-netrtk-reliability/) |

### Cordless Pool Cleaners (11 Models) — [Category Hub](https://cnvsglobal.com/pool-cleaners/)

| Global Model | Chinese Domestic SKU | Region Lock | Voltage (CN → Global) | Detail |
|---|---|---|---|---|
| **Beatbot AquaSense 2 Pro** | `Beatbot AquaSense 2 Pro` | `UNLOCKED` Unlocked Global Product — Heavy Lithium Freight & Regional Warranty Only | 100–240V/50–60Hz Inductive Charging Dock (Universal Input) → 100–240V/50–60Hz Universal Inductive Charging Dock | [Audit](https://cnvsglobal.com/model/beatbot-aquasense-2-pro-issues-reliability/) |
| **Beatbot AquaSense 2** | `Beatbot AquaSense 2` | `UNLOCKED` Unlocked Global Product — Regional Warranty & Battery Freight Only | 100–240V/50–60Hz Inductive Charging Dock → 100–240V/50–60Hz Universal Inductive Charging Dock | [Audit](https://cnvsglobal.com/model/beatbot-aquasense-2-issues-reliability/) |
| **Beatbot AquaSense Pro** | `Beatbot AquaSense Pro` | `UNLOCKED` Unlocked Global Product — Regional Warranty Only | 100–240V/50–60Hz Inductive Charging Dock → 100–240V/50–60Hz Universal Inductive Charging Dock | [Audit](https://cnvsglobal.com/model/beatbot-aquasense-pro-issues-reliability/) |
| **Beatbot AquaSense** | `Beatbot AquaSense` | `UNLOCKED` Unlocked Global Product — Regional Warranty Only | 100–240V/50–60Hz Inductive Charging Dock → 100–240V/50–60Hz Universal Inductive Charging Dock | [Audit](https://cnvsglobal.com/model/beatbot-aquasense-issues-reliability/) |
| **Aiper Scuba S1 Pro** | `Aiper Scuba S1 Pro` | `UNLOCKED` Unlocked Global Product — Regional Warranty & Pin Care Only | 100–240V/50–60Hz DC Charging Adapter → 100–240V/50–60Hz Universal DC Adapter | [Audit](https://cnvsglobal.com/model/aiper-scuba-s1-pro-issues-reliability/) |
| **Aiper Scuba S1** | `Aiper Scuba S1` | `UNLOCKED` Unlocked Global Product — Regional Warranty Only | 100–240V/50–60Hz DC Adapter → 100–240V/50–60Hz Universal DC Adapter | [Audit](https://cnvsglobal.com/model/aiper-scuba-s1-issues-reliability/) |
| **Aiper Scuba N1/Seagull Pro** | `Aiper Scuba N1/Seagull Pro` | `UNLOCKED` Unlocked Global Product — Regional Warranty & Recall Batch Check | 100–240V/50–60Hz DC Adapter → 100–240V/50–60Hz Universal DC Adapter | [Audit](https://cnvsglobal.com/model/aiper-scuba-n1-seagull-pro-issues-reliability/) |
| **Aiper Surfer S2 (Solar Surface Skimmer)** | `Aiper Surfer S2/S1` | `UNLOCKED` Unlocked Global Product — Regional Warranty Only | Solar Panel + 100–240V DC Backup Charger → Solar Panel + 100–240V Universal DC Backup Charger | [Audit](https://cnvsglobal.com/model/aiper-surfer-s2-solar-skimmer-issues-reliability/) |
| **Wybot S2 Pro (Underwater Wireless Charging Dock)** | `Wybot S2 Pro` | `UNLOCKED` Unlocked Global Product — Regional Warranty & Submerged Dock Setup | 100–240V/50–60Hz Low-Voltage Transformer -> Submerged Inductive Dock → 100–240V/50–60Hz Universal Low-Voltage Transformer + IP68 Submerged Dock | [Audit](https://cnvsglobal.com/model/wybot-s2-pro-underwater-dock-issues-reliability/) |
| **Wybot S2** | `Wybot S2` | `UNLOCKED` Unlocked Global Product — Regional Warranty Only | 100–240V/50–60Hz DC Charger → 100–240V/50–60Hz Universal DC Charger | [Audit](https://cnvsglobal.com/model/wybot-s2-issues-reliability/) |
| **Wybot C1** | `Wybot C1` | `UNLOCKED` Unlocked Global Product — Regional Warranty Only | 100–240V/50–60Hz DC Charger → 100–240V/50–60Hz Universal DC Charger | [Audit](https://cnvsglobal.com/model/wybot-c1-budget-pool-robot-issues-reliability/) |

### Balcony Solar, Power Stations & Cameras (17 Models) — [Category Hub](https://cnvsglobal.com/power-stations-cameras/)

| Global Model | Chinese Domestic SKU | Region Lock | Voltage (CN → Global) | Detail |
|---|---|---|---|---|
| **EcoFlow DELTA 3 Plus** | `EcoFlow 3 Plus` | `HARD LOCK` Hard Hardware Voltage Lock (220V/50Hz Inverter) + Regional Warranty | 220V/50Hz AC Input & Output (CN 5-pin sockets, CCC only) → 120V/60Hz (US/CA, UL/FCC) or 230V/50Hz (EU Schuko/UK Type G/AU Type I) | [Audit](https://cnvsglobal.com/model/ecoflow-delta-3-plus-bms-calibration-voltage/) |
| **EcoFlow DELTA Pro 3** | `EcoFlow Pro 3` | `HARD LOCK` Hard Hardware Voltage Lock (220V/50Hz vs 120V/240V Split-Phase) | 220V/50Hz Single-Phase Only (CN sockets) → 120V/240V Split-Phase 60Hz (US/CA) or 230V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/ecoflow-delta-pro-3-voltage-bms-reliability/) |
| **EcoFlow RIVER 3/RIVER 3 Plus** | `EcoFlow 3` | `HARD LOCK` Hard Hardware Voltage Lock (220V/50Hz Inverter) | 220V/50Hz AC Output & Input (CN sockets) → 120V/60Hz (US/CA) or 230V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/ecoflow-river-3-voltage-bms-reliability/) |
| **Anker SOLIX C1000** | `Anker SOLIX C1000` | `HARD LOCK` Hard Hardware Voltage Lock (220V/50Hz vs 120V/60Hz) | 220V/50Hz AC Inverter (CN sockets) → 120V/60Hz (US/CA) or 230V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/anker-solix-c1000-voltage-bms-reliability/) |
| **Anker SOLIX F2000 (PowerHouse 767)** | `Anker SOLIX F2000` | `HARD LOCK` Hard Hardware Voltage Lock (220V/50Hz vs 120V/60Hz) | 220V/50Hz AC Inverter (CN sockets) → 120V/60Hz w/TT-30 RV Port (US/CA) or 230V/50Hz (EU/UK/AU) | [Audit](https://cnvsglobal.com/model/anker-solix-f2000-voltage-reliability/) |
| **DJI Power 1000** | `DJI Power 1000` | `HARD LOCK` Hard Hardware Voltage Lock (220V/50Hz Inverter) + Regional Warranty | 220V/50Hz AC Output (CN sockets, 2,200W) → 120V/60Hz (US/CA, 2,200W) or 230V/50Hz (EU/UK/AU, 2,200W) | [Audit](https://cnvsglobal.com/model/dji-power-1000-voltage-sdc-reliability/) |
| **DJI Osmo Pocket 3** | `DJI Osmo Pocket 3` | `UNLOCKED` Unlocked Globally — Regional Warranty & Care Refresh Trap | 5V/9V/12V USB-C PD Charging (Universal Worldwide) → USB-C PD Universal Worldwide | [Audit](https://cnvsglobal.com/model/dji-osmo-pocket-3-china-vs-global-warranty/) |
| **DJI Air 3S** | `DJI Air 3S` | `UNLOCKED` Unlocked — GPS Auto FCC/CE Switch, Regional Care Refresh & Customs Risk | USB-C PD 65W–100W Charging Hub (Universal Worldwide) → USB-C PD Universal Worldwide | [Audit](https://cnvsglobal.com/model/dji-air-3s-china-vs-global-fcc-ce-warranty/) |
| **DJI Mini 4 Pro** | `DJI Mini 4 Pro` | `UNLOCKED` Unlocked — GPS Auto FCC/CE Switch, EU C0 120m Cap & Regional Warranty | USB-C PD 30W+ Charging (Universal Worldwide) → USB-C PD Universal Worldwide | [Audit](https://cnvsglobal.com/model/dji-mini-4-pro-china-vs-global-fcc-ce-c0/) |
| **Insta360 Ace Pro 2** | `Insta360 Ace Pro 2` | `UNLOCKED` Unlocked Globally — Regional Warranty & FlexiCare Only | USB-C PD Fast Charging (Universal Worldwide) → USB-C PD Universal Worldwide | [Audit](https://cnvsglobal.com/model/insta360-ace-pro-2-china-vs-global-warranty/) |
| **Insta360 X4 (8K 360 Camera)** | `Insta360 X4` | `UNLOCKED` Unlocked Globally — Regional Warranty & Lens Repair Trap | USB-C PD Charging (Universal Worldwide) → USB-C PD Universal Worldwide | [Audit](https://cnvsglobal.com/model/insta360-x4-china-vs-global-warranty/) |
| **Zendure SolarFlow Hyper 2000 (+ AB2000S)** | `Zendure SolarFlow Hyper 2000` | `HARD LOCK` Hard Regional Grid-Tie Lock (230V/50Hz VDE-AR-N 4105 Only) | EU-Built Export Model: 230V/50Hz Schuko Grid-Tie (800W feed-in/1,200W bidirectional AC) → 230V/50Hz EU VDE-AR-N 4105 (NOT compatible with US 120V/60Hz or JP 100V) | [Audit](https://cnvsglobal.com/model/zendure-solarflow-hyper-2000-winter-vde-reliability/) |
| **Zendure SolarFlow 2400 AC (+ AB2000S/AB3000X)** | `Zendure SolarFlow 2400 AC` | `HARD LOCK` Hard Regional Grid-Tie Lock (230V/50Hz EU Only + 800W vs 2,400W Rules) | EU-Built Export Model: 230V/50Hz AC-Coupled (800W Schuko/2,400W Dedicated Circuit) → 230V/50Hz EU Only (VDE-AR-N 4105/CE) | [Audit](https://cnvsglobal.com/model/zendure-solarflow-2400-ac-balkonkraftwerk-reliability/) |
| **Anker SOLIX Solarbank 2 E1600 Pro** | `Anker SOLIX Solarbank 2 E1600 Pro` | `HARD LOCK` Hard Regional Grid-Tie Lock (230V/50Hz EU VDE-AR-N 4105 Only) | EU-Built Export Model: 230V/50Hz Schuko (800W Grid-Tie + 1,000W–1,200W Off-Grid AC Socket) → 230V/50Hz EU Only (CE/VDE-AR-N 4105) | [Audit](https://cnvsglobal.com/model/anker-solix-solarbank-2-e1600-pro-winter-reliability/) |
| **Marstek Venus E (5.12 kWh AC-Speicher)** | `Marstek Venus E` | `HARD LOCK` Hard Regional Grid-Tie Lock (230V/50Hz EU Only + 60 kg Hazmat Weight) | EU-Built Export Model: 230V/50Hz Pure AC-Coupled (800W Schuko/2,500W Dedicated Circuit) → 230V/50Hz EU Only (CE/VDE-AR-N 4105) | [Audit](https://cnvsglobal.com/model/marstek-venus-e-5kwh-ac-speicher-reliability/) |
| **DJI Mavic 4 Pro** | `DJI Mavic 4 Pro` | `UNLOCKED` Unlocked — GPS Auto FCC/CE Switch, No EU C2 Label & China-Only Warranty | USB-C PD fast charging hub (universal 100–240V brick) → USB-C PD universal worldwide | [Audit](https://cnvsglobal.com/model/dji-mavic-4-pro-china-vs-global-c2-care-refresh/) |
| **Insta360 X5** | `Insta360 X5` | `UNLOCKED` Unlocked App — Regional Warranty, Care Plan & Japan Risk | USB-C charging (universal) → USB-C charging (universal) | [Audit](https://cnvsglobal.com/model/insta360-x5-china-vs-global-warranty-giteki/) |

### No-Subscription Local Security Cameras (11 Models) — [Category Hub](https://cnvsglobal.com/security-cameras/)

| Global Model | Chinese Domestic SKU | Region Lock | Voltage (CN → Global) | Detail |
|---|---|---|---|---|
| **Reolink Altas PT Ultra** | `Reolink Altas PT Ultra` | `UNLOCKED` Unlocked Global Hardware — Zero Subscription & No Region Lock | 5V/2A USB-C Charging + 6W Solar Panel (20,000 mAh Internal Battery) → 5V/2A USB-C Universal + 6W Solar Panel (Standard 5V/2A Brick Only) | [Audit](https://cnvsglobal.com/model/reolink-altas-pt-ultra-winter-charging-reliability/) |
| **Reolink Argus 4 Pro** | `Reolink Argus 4 Pro` | `UNLOCKED` Unlocked Global Hardware — Zero Subscription & No Region Lock | 5V/2A USB-C + 6W Solar Panel (Internal Li-ion Battery) → 5V/2A USB-C Universal + 6W Solar Panel | [Audit](https://cnvsglobal.com/model/reolink-argus-4-pro-180-colorx-reliability/) |
| **Reolink RLK8-800B4/RLK8-811B4 4K PoE NVR System** | `Reolink RLK8-800B4/811B4` | `UNLOCKED` Unlocked Global Hardware — $0/Month 24/7 Local NVR (No Cloud Lock) | 100–240V/50–60Hz NVR Power Adapter (48V PoE Output to Cameras) → 100–240V/50–60Hz Universal NVR Adapter (Regional Plug Included) | [Audit](https://cnvsglobal.com/model/reolink-rlk8-800b4-811b4-poe-nvr-no-subscription/) |
| **Reolink TrackMix PoE** | `Reolink TrackMix PoE` | `UNLOCKED` Unlocked Global Hardware — $0/Month PoE & RTSP/ONVIF Open | 48V IEEE 802.3af PoE (or 12V/2A DC) → 48V IEEE 802.3af PoE Universal Standard | [Audit](https://cnvsglobal.com/model/reolink-trackmix-poe-dual-lens-tracking-reliability/) |
| **eufyCam S3 Pro (2-Cam/4-Cam Kit + HomeBase S380)** | `eufyCam S3 Pro + HomeBase S380` | `UNLOCKED` Unlocked Global Hardware — $0/Month Local 16TB HomeBase S380 | HomeBase S380: 100–240V Universal DC · Cameras: Built-In SolarPlus 2.0 + USB-C → 100–240V/50–60Hz Universal HomeBase + SolarPlus 2.0 | [Audit](https://cnvsglobal.com/model/eufycam-s3-pro-homebase-s380-no-subscription/) |
| **Eufy SoloCam S340** | `Eufy SoloCam S340` | `UNLOCKED` Unlocked Global Hardware — $0/Month Standalone Solar | Detachable 2.2W Solar Panel + 5V USB-C → Detachable 2.2W Solar Panel + 5V USB-C Universal | [Audit](https://cnvsglobal.com/model/eufy-solocam-s340-dual-camera-solar-reliability/) |
| **Eufy Video Doorbell E340** | `Eufy Video Doorbell E340` | `UNLOCKED` Unlocked Global Hardware — $0/Month Ring Doorbell Replacement | Removable Rechargeable Battery or 8–24V AC Existing Doorbell Transformer → Removable 6,500 mAh Battery or 8–24V AC (10VA+) Hardwired Trickle-Charge | [Audit](https://cnvsglobal.com/model/eufy-video-doorbell-e340-no-subscription-issues/) |
| **TP-Link Tapo C425 Solar Kit** | `TP-Link Tapo C425` | `YELLOW` Strict Ecosystem Split | 10,000 mAh Internal Battery + Solar Panel (5V USB Charging) → 10,000 mAh Internal Battery + Tapo A201 Solar Panel (5V USB) | [Audit](https://cnvsglobal.com/model/tp-link-tapo-c425-solar-kit-region-reliability/) |
| **TP-Link Tapo C520WS** | `TP-Link Tapo C520WS` | `YELLOW` Strict Ecosystem Split | 100–240V/50–60Hz -> 9V DC Outdoor Adapter → 100–240V/50–60Hz Universal -> 9V DC Adapter | [Audit](https://cnvsglobal.com/model/tp-link-tapo-c520ws-wired-247-no-subscription/) |
| **Aqara Camera Hub G5 Pro (PoE/Wi-Fi)** | `Aqara G5 Pro` | `HARD LOCK` Hard Regional Server Lock (CN Aqara Locked to Mainland China Server) | PoE (IEEE 802.3af) or 5V/2A USB-C (Wi-Fi Variant) → PoE (802.3af) or 5V/2A USB-C Universal | [Audit](https://cnvsglobal.com/model/aqara-camera-hub-g5-pro-region-lock-hksv/) |
| **Xiaomi Outdoor Camera CW700S/C500 Dual** | `Xiaomi CW700S/C500` | `HARD LOCK` Hard Cloud/Mi Home Mainland Server + +86 Region Lock | 100–240V/50–60Hz -> 12V/1A DC Adapter (CN Type A Plug) → 100–240V/50–60Hz Universal -> 12V/1A DC (Regional Plug) | [Audit](https://cnvsglobal.com/model/xiaomi-outdoor-camera-cw700s-c500-china-region-lock/) |

## License

MIT License. Last synced: `2026-12-22`.
