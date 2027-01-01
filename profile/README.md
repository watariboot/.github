<!-- SPDX-License-Identifier: MIT -->
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/hero-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/hero-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/hero-light.svg" width="100%" alt="Watari Boot. 渡, to cross over. A triangular truss bridge, the Watari EL2 layer (vGIC, PSCI, timer, IPI), joins the Apple Silicon shore (AIC, FIQ) to the Windows 11 ARM64 shore (wants GIC, PSCI).">
</picture>

# Windows 11 ARM64 on Apple Silicon, with no macOS underneath

An open research project to boot Windows natively on Macs, starting with the M1, through one minimal EL2 layer.

**Why it is hard:** Windows expects a GIC interrupt controller and PSCI. Apple Silicon has its own AIC, delivers its timers as FIQ, and we cannot change Windows.

> **Not usable yet.** Nothing can be installed. Every run on real hardware is tethered to a second machine.

## The boot chain

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/chain-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/chain-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/chain-dark.svg">
  <img src="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/chain-light.svg" width="100%" alt="Boot chain: iBoot, then m1n1 (the Asahi bootloader), then Watari EL2 (vGIC, PSCI, timer, IPI), then EDK2 UEFI with our ACPI tables, then Windows 11 ARM64 at EL1. Today a second machine feeds m1n1 over USB and everything after it runs from RAM.">
</picture>

## How far across

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/progress-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/progress-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/progress-dark.svg">
  <img src="https://raw.githubusercontent.com/watariboot/.github/main/profile/img/progress-light.svg" width="100%" alt="Done: lock screen in QEMU (2026-10-20); Windows 11 Setup starts from a USB stick on a real M1 with eight cores; the internal keyboard and trackpad work in Setup (2027-01-01). We are here. Not done: boot without a second machine, installing Windows, internal SSD driver, Wi-Fi, audio and graphics acceleration drivers.">
</picture>

## The failures are public

**63 numbered entries** of dead ends, wrong guesses and traps, each written down. Start there if you like real debugging: **[FAILURES.md](https://github.com/ZonatedCord/WatariBoot/blob/main/docs/FAILURES.md)**

[Project](https://github.com/ZonatedCord/WatariBoot#readme) · [Status](https://github.com/ZonatedCord/WatariBoot/blob/main/docs/STATUS.md) · [FAQ](https://github.com/ZonatedCord/WatariBoot/blob/main/docs/FAQ.md) · [Contributing](https://github.com/ZonatedCord/WatariBoot/blob/main/docs/CONTRIBUTING.md)

<sub>Independent project. Not affiliated with, endorsed by or sponsored by Apple or Microsoft.</sub>
