# OpenWrt device dataset

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25453589-blue)](https://doi.org/10.5281/zenodo.25453589)

**Cite:** HomeSwitches (2026), *OpenWrt Device Dataset*, Zenodo. doi:[10.5281/zenodo.25453589](https://doi.org/10.5281/zenodo.25453589). Maintained at https://www.homeswitches.com/data/

An open dataset of 315 OpenWrt-supported devices that are still on sale: routers, access points, switches, travel routers, range extenders and single-board computers. For each device: hardware version, device type, current OpenWrt release and target, SoC, CPU cores and clock, flash, RAM, Ethernet ports, Wi-Fi generation, WLAN hardware, USB and the year it became available.

Maintained at [homeswitches.com](https://www.homeswitches.com/), where the same data powers sortable OpenWrt hardware tables with daily prices.

Based on the [OpenWrt Table of Hardware](https://openwrt.org/toh/start) (CC BY-SA 4.0), filtered to devices that are still sold and run a current OpenWrt release.

> **These files are a dated snapshot and may be out of date.** The current dataset lives at **[homeswitches.com/data/](https://www.homeswitches.com/data/)**. Download the latest there, or call the CORS-enabled endpoints below. Each file in `data/` carries its export date in the filename so you always know how old your copy is.

## What's inside

| File | Rows | What it is |
|------|------|------------|
| [`data/openwrt-devices-2026-12-07.csv`](data/openwrt-devices-2026-12-07.csv) | 315 | One flat row per device. |
| [`data/openwrt-devices-2026-12-07.json`](data/openwrt-devices-2026-12-07.json) | 315 | The same rows as JSON (mirror of the live API). |

Prices are not included.

## Quick start

The files in `data/` are ready to use as-is. If you'd rather hit a live endpoint (CORS-enabled, cached, no key, no rate limit):

```bash
# JSON: { source, license, attribution, credits, count, openwrt-devices: [...] }
curl -s https://www.homeswitches.com/data/openwrt-devices.json | jq '.["openwrt-devices"][0]'

# Flat CSV
curl -s https://www.homeswitches.com/data/openwrt-devices.csv
```

## Columns

| Column | Meaning |
|--------|---------|
| `name` | Display name (brand + model). |
| `brand` | Manufacturer. |
| `model` | Model name. |
| `version` | Hardware version or revision, where the model has more than one. OpenWrt support can differ between revisions. |
| `device_type` | WiFi Router, WiFi AP, Switch, Single Board Computer, Travel Router, Range Extender... |
| `openwrt_release` | Current OpenWrt release that supports the device. |
| `openwrt_target` | OpenWrt target/subtarget (e.g. `mediatek/filogic`). |
| `soc` | System on chip. |
| `cpu_cores` | CPU cores. |
| `cpu_mhz` | CPU clock in MHz. |
| `flash_mb` | Flash storage in MB. |
| `ram_mb` | RAM in MB. |
| `ethernet` | Wired ports, e.g. `4x 1G, 1x 2.5G`. |
| `wifi` | Wi-Fi generation (`Wi-Fi 4` to `Wi-Fi 7`). |
| `wlan_hardware` | Wireless chips. |
| `usb` | `1` if the device has a USB port, `0` if not. |
| `available_year` | Year the device became available. |
| `url` | The device's page on homeswitches.com, with details and price history. |

An empty cell means the value isn't recorded.

## Methodology

- Device data is imported from the OpenWrt Table of Hardware.
- Only devices that are still sold and run a current OpenWrt release are included.
- The Wi-Fi generation and the wired-port summary are derived from the Table of Hardware fields.
- Always check the OpenWrt device page for your exact hardware revision before flashing.

## Licence & attribution

Licensed under [Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/); full text in [`LICENSE`](LICENSE). The dataset is built on the OpenWrt Table of Hardware, which is CC BY-SA 4.0, so it carries the same licence.

- **You can:** copy, modify, redistribute and build on it, including commercially.
- **You must:** credit both sources and share what you build on it under the same licence, e.g.
  ```
  OpenWrt device data by homeswitches.com, based on the OpenWrt Table of Hardware (openwrt.org/toh), CC BY-SA 4.0
  ```

OpenWrt does not endorse this project; see [`NOTICE`](NOTICE).

## Corrections

Spotted a wrong value? If it comes from the Table of Hardware, the best fix is upstream at [openwrt.org/toh](https://openwrt.org/toh/start), and it will flow into the next refresh. Otherwise open an issue, or use the contact form at [homeswitches.com](https://www.homeswitches.com/).
