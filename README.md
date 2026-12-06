# spx-omarchy: Omarchy on the Surface Pro X

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Claude%20%7C%20Cursor%20%7C%20Codex-black?style=flat-square&logo=anthropic)](https://github.com/zankkas/spx-omarchy#fast-path-hand-it-to-your-agent)
[![Surface Pro X](https://img.shields.io/badge/Surface%20Pro%20X-SQ1%20Validated-0078D4?style=flat-square)](https://github.com/zankkas/spx-omarchy#verified-on--hardware-matrix)
[![Tests](https://github.com/zankkas/spx-omarchy/actions/workflows/ci.yml/badge.svg)](https://github.com/zankkas/spx-omarchy/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

Scripted, reproducible **Omarchy (Hyprland + Wayland) for the Surface Pro X**
(validated on SQ1; SQ2 untested, community reports welcome). An installer that
stops rather than guesses, 55+ regression tests, and an agent skill that drives
the whole path.

## The short version

- **What it does:** turns a Surface Pro X into a working Hyprland desktop in one
  scripted pass, with an agent doing the driving.
- **What you need:** the device (validated on SQ1), a USB stick, a USB WiFi
  dongle, and an NVMe you can erase.
- **What you get:** a keyboard-first ARM64 Linux desktop that idles in a
  fraction of the RAM Windows 11 spends before you open anything.

Under Windows 11 this machine idles with six to seven of its eight gigabytes
already gone. That is not a hardware problem. It is the reason this repo exists.

## Fast path: hand it to your agent

Paste this link into your agent:

**https://github.com/zankkas/spx-omarchy/blob/main/SETUP.md** ([same file here](SETUP.md))

It clones the repo, reads the skill, and starts the preflight. You can also
install the skill directly with `npx skills add zankkas/spx-omarchy`, or clone
the repo, open your agent in that folder, and say **"spx, set up the machine"**
(the boot gateway `AGENTS.md` loads the skill on the first turn).

Either way the agent builds everything it can from its side: device preflight
(SQ1 vs SQ2, NVMe size), the recovery kit, the console live USB, and the exact
commands. What is left is yours, because it happens on the device: booting from
the USB (Volume Up + Power), running the installer at the console, and the first
login. If something misbehaves, bring the symptom back and the agent works the
decision trees with you.

The installer is a dry run by default. The real install requires you to type
`ERASE <target>` yourself, and the agent reads the plan with you before anything
is written.

## Do it yourself

The full manual path, with the stage-1 detail and the gates, is in
[`docs/install-guide.md`](docs/install-guide.md). The order:

1. **Assemble the recovery kit** (one-time). Either capture it from a temporary
   linux-surface install, or run `installer/spxo-prep` on any host (macOS,
   Linux, or WSL), which builds the exact kit from upstream sources in about ten
   minutes.
2. **Build the console live USB** (`installer/spxo-iso-rebuild`). It repacks the
   upstream Omarchy AArch64 ISO into a root console; because its live kernel is
   generic `linux-aarch64`, the Type Cover keyboard is dead during the live
   phase. Plug in an external USB keyboard (or use a `linux-surface`-based live
   USB from a stage-1 clone).
3. **Plug in a USB WiFi dongle.** The internal WCN3990 radio does not probe on
   SQ1.
4. **Run the installer** from the live USB, as root:

   ```sh
   bash /path/to/spx-omarchy-install            # dry run: full plan, zero writes
   bash /path/to/spx-omarchy-install --apply    # then type: ERASE /dev/nvme0n1
   ```

5. **Reboot** via Volume Up + Power → Boot Configuration → internal disk.
6. **First login:** `omarchy-provision-user && omarchy-provision-first-run`.

Safety posture: dry-run is the default; the target must be an NVMe `TYPE=disk`
that is not the boot media or removable; overrides are restricted to loop
devices for testing; a missing boot artifact aborts the install instead of
"succeeding" into a black screen.

## Updating

The install pulls from one Omarchy channel, `stable` by default, and the
`[omarchy]` repo must stay first in `pacman.conf`, or a hyprland pin can abort the
next upgrade if it is not.

```sh
bash installer/spxo-channel             # which channel am I on, and is it first?
sudo bash installer/spxo-repo-restore   # repair a missing or misplaced [omarchy] repo
omarchy update
```

[`docs/install-guide.md`](docs/install-guide.md) section 7 has the channel table,
the ordering rule, what an update moves, the verification list, and the rollback
path.

## Why it is hard

The stock path does not work here. The internal WiFi does not probe, the Type
Cover keyboard dies in every generic ARM live environment, the stock Omarchy
installer targets x86-64, and the boot chain (kernel, devicetree, firmware,
GRUB) needs Surface-specific pieces assembled by hand. A working install
traditionally takes days of blind console debugging.

The approach: keep the proven Surface boot path (`linux-surface` kernel, the
`sc8180x-surface-pro-x` devicetree, QCOM firmware, and GRUB `arm64-efi` with a
`devicetree` line) and layer the Omarchy package stack on top via online
pacstrap from the Omarchy AArch64 repository plus Arch Linux ARM mirrors. The
Omarchy `linux-aarch64` kernel and Limine boot path are deliberately not used;
they do not work on SQ1.

The result is an 8 GB Surface Pro X running a full Hyprland desktop with
gigabytes of RAM to spare, fast enough for real work instead of choking under
Windows 11.

## Verified on & hardware matrix

| Variant / Component | Status | Notes |
|---|---|---|
| **Surface Pro X SQ1** | Validated (daily service) | `linux-surface` 6.18.3-1-surface+ (aarch64), GRUB `arm64-efi`, plain ext4 install + UEFI supervisor password |
| **Surface Pro X SQ2** | Untested | Community reports welcome via [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| **Internal WiFi (WCN3990)** | Unsupported on SQ1 | Use a USB WiFi dongle (`rtl8xxxu` 5 GHz recommended) |
| **LUKS full-disk encryption** | Experimental / blocked | Three verified SQ1 installs produced a dark first boot (`docs/known-issues.md`) |

- **Regression tests:** `python3 -m unittest discover -s tests -v` runs the
  installer's logic against real assertions (Arch Linux CI runs with real
  `pacman-conf`; macOS uses a stub for the channel-reader test).
- Repository URLs verified live (2026-11-02):
  `pkgs.omarchy.org/{stable,rc,edge}/aarch64` and `arm-mirror.omarchy.org` (all
  unsigned DBs; the installer sets `SigLevel = Never` for exactly these).

**Honest caveats.** LUKS is experimental: three fully verified LUKS installs on
SQ1 produced a dark first boot, a firmware-class early-console wall. The
supported posture is a plain install plus a **Surface UEFI supervisor password**,
which protects the boot chain (though not data-at-rest). Read
[`docs/known-issues.md`](docs/known-issues.md) before considering LUKS. Kits
vary between devices, which is why the skill carries decision trees instead of
one fixed script. The USB image is not hosted yet; the install guide documents
building it.

## When it breaks

`docs/known-issues.md` carries the symptom-first tables: dead keyboard, dark
boot, no WiFi, SDDM login loop, missing Bluetooth address, pacstrap surprises,
and a broken `[omarchy]` repo after an update. The same trees are inside the
skill, so an agent can work them with you.

## Credits

This stands on other people's shoulders. Without each of these, the install is
not possible:

- **[linux-surface](https://github.com/linux-surface/linux-surface):** the
  foundation: the kernel, the `sc8180x-surface-pro-x` devicetree, the firmware
  packages, and most of the install knowledge for this device. If this project
  helped you, star or sponsor them; they are the reason a Surface Pro X runs
  Linux at all.
- **[Omarchy](https://github.com/omacom/omarchy):** the userland: package
  lists, runtime, AArch64 repository, and the `omarchy.n1x_recovery=1` boot flag
  that makes its ISO usable as a console install host.
- **[Arch Linux ARM](https://archlinuxarm.org):** the base AArch64 system and
  `pacstrap`, via the Omarchy arm-mirror.
- **[Hyprland](https://github.com/hyprwm/Hyprland):** the desktop itself.

Boot-chain debugging specific to this device (the empty-DTB hang, the GRUB
`devicetree` entry, SDDM and WiFi quirks) was worked out in this project's own
install sessions and is codified in `docs/known-issues.md` and the agent skill.

## License

MIT; see `LICENSE`.
