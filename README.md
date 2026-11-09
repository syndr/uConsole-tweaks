# uConsole-tweaks

Small standalone tweaks for the [ClockworkPi uConsole](https://www.clockworkpi.com/uconsole), packaged as a single `.deb`. Each tweak lives under `tweaks/<name>/` in the source tree; the build script bundles them all into one `uconsole-tweaks` package.

These tweaks assume the third-party [uConsole Trackpad Keyboard](https://hack2you.tech/products/uconsole-trackpad-keyboard) — a ZMK-based replacement keyboard made by [lululvlv](https://forum.clockworkpi.com/u/lululvlv) and sold at [hack2you.tech](https://hack2you.tech/products/uconsole-trackpad-keyboard). The gamepad keys and trackball behavior they hook into come from that device. Both the original keyboard and the v2 are supported on their stock [firmware](https://github.com/Bill-lulu/uc9900); see [`keyd-uconsole`](tweaks/keyd-uconsole#firmware-variants) for how they differ.

If you have the **stock uConsole keyboard**, flash the [qmk-uconsole](https://github.com/j1n6/qmk-uconsole) firmware to it instead — it offers superior features and is the recommended setup.

For larger systems built around uConsole-specific behavior (sleep / power management, etc.) see the sibling repo [uConsole-sleep](https://github.com/syndr/uConsole-sleep).

## Tweaks

| Name | What it does |
| --- | --- |
| [`zmk-cursor-scroll`](tweaks/zmk-cursor-scroll) | While the gamepad `Select` key is held, the trackball drives the scroll wheel instead of the cursor. |
| [`keyd-uconsole`](tweaks/keyd-uconsole) | keyd config scoped to the ZMK keyboard sub-device — maps Tab (hold) → Super, and is what enables the keyd virtual keyboard that `zmk-cursor-scroll` depends on. |
| [`battery-gauge`](tweaks/battery-gauge) | `uconsole-battery`, a battery percentage for a waybar custom module. Shows the AXP223 PMIC's own percentage (the BMC) while it is trustworthy, and switches to a charge count / voltage-based state-of-charge estimate whenever the BMC is detected stuck (classically kernel `capacity` pinned at 100%) or scaled for a different pack than the one configured. With uConsole-sleep ≥ 1.8 the tooltip also explains the CPU governor, and an optional waybar menu selects a CPU profile for the current boot. |
| [`ocp8178-backlight`](tweaks/ocp8178-backlight) | DKMS build of the backlight driver that exposes all 32 brightness levels of the OCP8178 instead of the stock driver's 10, so the brightness keys step ~3% instead of ~11%. |
| [`camera`](tweaks/camera) | `uconsole-camera`, a camera app for a CSI camera module laid out for the 1280x720 screen (forked from Picamera2's `app_full.py`) — full-resolution stills, HDR, video, autofocus, exposure / white balance, digital zoom, save location and remembered preferences. |

## Install

```sh
make install      # builds uconsole-tweaks.deb and runs `apt install -y ./uconsole-tweaks.deb`
```

`apt install` of a local deb auto-resolves the declared `Depends:` (currently `python3`, `python3-evdev`, `keyd`, `dkms`), so you don't need a separate `make deps` step. The `ocp8178-backlight` module is built by DKMS at install time for every installed kernel that has headers (`linux-headers-<version>`, from the same ClockworkPi apt repo as the kernel), so both the 4K and 16K page-size kernels are covered. The `camera` tweak's libraries (`python3-picamera2`, `python3-pyqt5`, `python3-opengl`, `python3-opencv`) are `Recommends:`, which `apt` also installs by default.

To just build the deb without installing:

```sh
make build
ls uconsole-tweaks.deb
```

## Uninstall

```sh
make uninstall    # dpkg -r uconsole-tweaks
```

## Other targets

```sh
make status       # systemctl status for shipped services
make logs         # journalctl -f -u <each shipped service>
make reinstall    # clean + install
make clean        # remove build artifacts
make help         # list all targets
```

## Adding a new tweak

1. Create `tweaks/<your-tweak>/` with the files it needs (script, unit, udev rule, ...).
2. Extend `make_uconsole-tweaks_package.sh` to copy the new files into the staging tree and (if it ships a systemd unit) enable it in `DEBIAN/postinst` and disable it in `DEBIAN/prerm`.
3. Add it to the `SERVICES :=` line in the `Makefile` if you want it picked up by `make status` / `make logs`.
4. Document it in this README.

## License

MIT — see [LICENSE](LICENSE).
