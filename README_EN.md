<p align="center">
  <img src="assets/logo (1).png" width="240" alt="VOLT logo">
</p>

# VOLT

**Local energy management for the home**

**Project website:** [volt-os.web.app](https://volt-os.web.app/)

VOLT is a developing system that brings together information from solar power, heating, the electricity grid and household devices.

The goal is to give the user one clear view of what is happening with energy across the whole home: how much is being produced, how much is being used, what grid electricity costs and when energy can be used more effectively.

## Update: one interface and control of real devices

The public update dated 28 September 2026 presents a shared desktop/mobile
interface and readings and control for selected real devices: plugs, lighting
and devices connected through a gateway. Communication paths being tested
include Tasmota, Matter and Zigbee.

We are developing the “Add to VOLT” process, device-state confirmation and
resilience to delayed readings. Next steps include simpler device onboarding,
more verified integrations and connecting further parts of the home.

## What VOLT does

- collects available data from different devices and services,
- organises that data so it can be analysed together,
- shows production, consumption and cost in one place,
- helps identify when solar energy can be used more effectively,
- supports automatic actions only where a device can be controlled safely and predictably,
- works locally wherever practical and uses a manufacturer service only when a specific device requires it.

## Why VOLT exists

Home energy systems usually work separately. Solar has one application, heating another, household devices another, while energy and cost data may be available somewhere else again.

VOLT is being built to bring these pieces together without making the whole system dependent on equipment from a single manufacturer.

## How the project is developed

VOLT is tested with real devices and a real residential energy installation.

The basic rule is simple: the system should show only what it actually knows. Missing data is not treated as zero, and control functions are enabled only when a specific device can perform them safely and predictably.

Current work includes:

- household devices and their energy use,
- solar production and available surplus energy,
- heating and heat-pump integration,
- electricity import and export balance,
- tariffs and actual energy cost,
- automatic decisions about how energy should be used.

## Selected screens

Real screenshots captured on October 24, 2026: seven views on desktop (1440×900) and mobile (390×844).

The same views are available on the [VOLT website](https://volt-os.web.app/#demo). Readings, missing-data markers and cost estimates remain visible.

### Desktop

#### Home
Monitored power, temperatures and selected devices.

![VOLT — Home desktop](assets/screenshots/2026-10-24/home-desktop.png)

#### Devices
Devices in the session, their readings and states.

![VOLT — Devices desktop](assets/screenshots/2026-10-24/devices-desktop.png)

#### Solar PV
Solar production and reading history.

![VOLT — Solar PV desktop](assets/screenshots/2026-10-24/pv-desktop.png)

#### KOSPEL heat pump
Temperatures and reading history from the manufacturer cloud.

![VOLT — KOSPEL heat pump desktop](assets/screenshots/2026-10-24/kospel-desktop.png)

#### Home ↔ Grid
ENEA file import for October 6, 2026, with its data period shown.

![VOLT — Home ↔ Grid desktop](assets/screenshots/2026-10-24/grid-desktop.png)

#### Wallet
Estimated import costs and costs of monitored points.

![VOLT — Wallet desktop](assets/screenshots/2026-10-24/wallet-desktop.png)

#### Market
The active tariff and energy price components.

![VOLT — Market desktop](assets/screenshots/2026-10-24/market-desktop.png)

### Mobile

#### Home
Monitored power, temperatures and selected devices.

<img src="assets/screenshots/2026-10-24/home-mobile.png" alt="VOLT — Home mobile" width="320">

#### Devices
Devices in the session, their readings and states.

<img src="assets/screenshots/2026-10-24/devices-mobile.png" alt="VOLT — Devices mobile" width="320">

#### Solar PV
Solar production and reading history.

<img src="assets/screenshots/2026-10-24/pv-mobile.png" alt="VOLT — Solar PV mobile" width="320">

#### KOSPEL heat pump
Temperatures and reading history from the manufacturer cloud.

<img src="assets/screenshots/2026-10-24/kospel-mobile.png" alt="VOLT — KOSPEL heat pump mobile" width="320">

#### Home ↔ Grid
ENEA file import for October 6, 2026, with its data period shown.

<img src="assets/screenshots/2026-10-24/grid-mobile.png" alt="VOLT — Home ↔ Grid mobile" width="320">

#### Wallet
Estimated import costs and costs of monitored points.

<img src="assets/screenshots/2026-10-24/wallet-mobile.png" alt="VOLT — Wallet mobile" width="320">

#### Market
The active tariff and energy price components.

<img src="assets/screenshots/2026-10-24/market-mobile.png" alt="VOLT — Market mobile" width="320">

[Capture notes and image dimensions](assets/screenshots/2026-10-24/README.md).

## Project status

VOLT is under active development and has not yet reached full production deployment. Individual parts are added and verified step by step using real equipment.

A simplified project status is available in [PROJECT_STATUS.md](PROJECT_STATUS.md).

The near-term development plan is available in [ROADMAP.md](ROADMAP.md).

## Cooperation

We are interested in working with:

- energy and smart-home equipment manufacturers,
- solar and heat-pump installers,
- companies interested in pilot deployments,
- technology partners,
- investors and programmes supporting new energy solutions.

We are particularly interested in device testing opportunities, access to integration documentation and real installations where further parts of the system can be verified.

**Website:** [volt-os.web.app](https://volt-os.web.app/)

## Source code

This repository is intended as a public presentation of the project. The main VOLT source code remains private.

---

**VOLT — an independently developed energy management system.**

[Polska wersja](README.md)