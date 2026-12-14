# battery-gauge

A battery percentage for the uConsole that trusts the AXP223's own percentage
while it is working and falls back to a charge count and a voltage-based
estimate when it **gets stuck** or is **scaled for a different pack**.

Terminology: **BMC** below means the AXP223 power management chip and the
percentage it reports. "Gauge" means this tool.

## The problem

The uConsole's power management chip is an **AXP223**. It has a real coulomb-
counting fuel gauge, which the kernel exports as
`/sys/class/power_supply/axp20x-battery/capacity`, and when it works it is the
most accurate number available. But on these boards the BMC periodically
sticks — classically pinned at **100%** while the pack is actively discharging,
sometimes frozen at some other value:

```
$ cat /sys/class/power_supply/axp20x-battery/{status,capacity,voltage_now,current_now}
Discharging
100            # <- wrong
3621000        # 3.621 V under load — nowhere near full
-1376000       # -1.376 A, i.e. really discharging
```

Everything downstream trusts that register: `upower`, waybar's built-in
`battery` module, hyprlock, swaync. Net effect while it is stuck — no usable
battery indicator and **no low-battery warning** before the board hard-cuts
around 3.2 V. (The OCV curve's 0% point, 3.27 V open-circuit, sits just above
that cutoff, so the estimate reaches 0 right before the lights go out.)
Recalibrating the BMC itself is unreliable on these boards, and the voltage and current ADCs *are* accurate, so we use those as an
independent check.

## How it works

`/usr/local/bin/uconsole-battery` reads `status` / `capacity` / `voltage_now` /
`current_now`, and always computes a voltage-based state-of-charge estimate by
reconstructing the pack's open-circuit voltage from the loaded terminal voltage
and mapping it onto a Li-ion OCV curve:

```
OCV = V_terminal + |I| * R_internal   (discharging: add the sag back)
OCV = V_terminal - |I| * R_internal   (charging: remove the rise)
SoC = interpolate(OCV) on the Li-ion OCV curve
```

That estimate is then used to **judge the BMC**:

| BMC judged | Displayed value |
| --- | --- |
| healthy | kernel `capacity` (the BMC's percentage) |
| stuck | a charge count from the last trusted BMC value (see below), until the BMC moves again |
| mis-scaled | a charge count over the configured pack capacity (see *A BMC scaled for a different pack*) |

The BMC is flagged **stuck** when any of these trips:

1. It reads `100` while `Discharging` and the voltage estimate is below
   `STUCK_FULL_MAX_EST_PCT` (85) — the classic signature.
2. It disagrees with the voltage estimate by more than `STUCK_DISAGREE_PCT`
   (25) points.
3. It has not changed while at least `STUCK_NO_MOVE_PCT` (4%) of the pack has
   flowed in or out since it last changed, measured by integrating
   `current_now` across runs. At ~1.3 A on the stock pack that is ~12 minutes.

Once flagged it stays flagged (hysteresis) until the BMC moves to a *new*
value, in the direction the charge status implies, that lands within
`RECOVER_AGREE_PCT` (12) points of the current best figure (the charge count
when there is one, else the voltage estimate). If the `capacity` attribute is
unreadable the BMC is treated as stuck.

### The fallback: charge counting anchored on the BMC

When the BMC is flagged, the display does not jump to the voltage estimate.
Every healthy run re-anchors a **coulomb count** at the BMC's value; once the
BMC sticks, the count continues from that anchor using the integrated
current and the pack capacity (`last good % − mAh flowed / capacity × 100`).
That makes the switch-over seamless and keeps the fallback within a point or
two over hours, where the voltage estimate alone can be ten points off. The
voltage estimate bounds it: if the two drift more than `CC_REANCHOR_PCT` (15)
apart the count is re-anchored on the estimate. The count is also lost across
a sample gap longer than `MAX_SAMPLE_GAP_S` (a suspend, where the current
drawn is not seen) and when the BMC has been stuck since boot; in both cases
it is anchored on the voltage estimate instead and counts on from there. The
tooltip says which: "charge count from last good BMC 61%" or "charge count
from voltage est 58%".

### Learning from the healthy BMC

Everything the BMC teaches us while it works is persisted under
`$XDG_STATE_HOME/uconsole-battery/` (`~/.local/state/…`), survives reboots and
is used from then on. `uconsole-battery --calibration` prints it all; delete
the files to start over.

- **Pack capacity** (`capacity.json`) — described under *Time on battery,
  runtime, learned capacity* below. Scales the charge count, the runtime
  estimate and stuck rule 3.
- **Curve offsets** (`calibration.json`, `LEARN_CURVE`) — on every healthy
  discharging run, the difference between the BMC and the raw voltage
  estimate is fed into a running mean for the estimate's 5-point bin. Once a
  bin has `CAL_MIN_SAMPLES` (20) samples its offset is applied, interpolated
  between bins and tapered to zero within 10 points outside the learned range,
  clamped to ±`CAL_MAX_OFFSET_PCT` (15). This removes the systematic mismatch
  between the stock Li-ion curve and your cells (on the author's 21700 pack the
  raw estimate ran 9–14 points low), so the estimate is a better yardstick for
  stuck detection and a better anchor when there is no BMC value to anchor on.
  Samples with the BMC at 100 or ≤5 are skipped because it saturates there.
- **Internal resistance** (`calibration.json`, `LEARN_RESISTANCE`) — two
  consecutive discharging samples less than `R_LEARN_MAX_DT_S` (90 s) apart
  whose current differs by at least `R_LEARN_MIN_DI` (0.3 A) give
  `R = −ΔV / Δ|I|`, the same measurement `uconsole-battery-calibrate` makes
  with a forced load, taken passively from normal use. Values outside
  0.02–0.40 Ω are rejected; after `R_LEARN_MIN_SAMPLES` (10) steps the running
  mean replaces `R_INTERNAL_OHMS`. Useful when the pack has been changed and
  nobody re-ran the calibrate tool.
- **System draw ratio** (`calibration.json`, `SYS_FROM_RAILS`) — on battery,
  the pack's output divided by the CM5 / Pi 5 PMIC rail power
  (`vcgencmd pmic_read_adc`, averaged over 5 readings per run). The rails cover
  the compute module only, so the ratio accounts for the display, keyboard,
  NVMe and the 5 V boost converter's losses; ~1.7–1.9 on a uConsole CM5,
  roughly constant from idle to all cores busy. Pack and rail power are
  averaged separately and divided. Used for the charger estimate after
  `SYS_RATIO_MIN_SAMPLES` (10) runs on battery.

Tooltip text is escaped for Pango markup; a literal `<` or `&` in it (for
instance from `TEXT_FORMAT`) would otherwise blank the whole tooltip.

The tooltip's last line summarises the state: `Calibration: curve offset +9.2
here (6 bins, 412 samples); R 71 mΩ (learned, 38 steps)`.

The per-run state this needs (last reading, integrated charge flow since it
last changed, the stuck flag, the EMA of the estimate) lives in
`$XDG_RUNTIME_DIR/uconsole-battery.state`, along with the status timers and
averages described below; waybar re-runs the script on an interval with no
shared process. The time step between runs is capped at
`MAX_SAMPLE_GAP_S` (300 s), so a suspend or a stopped waybar doesn't book hours
of phantom charge flow.

### Time on battery, runtime, learned capacity

The tooltip also carries:

- **On battery / Charging for** — how long the current charge status has held.
  With the service the state survives reboots; without it the runtime state
  is wiped at reboot, so on the first run after boot the status is assumed to
  have held since the kernel came up (marked "since boot"). Suspend time counts, as it should for a wall-clock figure.
- **Remaining / Full in** — remaining charge divided by a moving average of
  the measured current with a `RUNTIME_TAU_S` (300 s) time constant, so a
  brief load spike doesn't swing it by an hour. Remaining charge is measured
  in the BMC's own units whenever the BMC is healthy: each time it moves a
  point, the mAh that flowed while it sat there is one sample of *mAh per
  point*, averaged over recent moves (`RATE_ALPHA`). That makes the figure
  immune to a wrong `PACK_CAPACITY_MAH` and to whatever capacity the AXP223
  scales its percent against (on the author's unit the BMC moves about
  three times faster than the nominal pack would suggest). Before the first
  move, and while the BMC is stuck or mis-scaled, the pack capacity is used
  instead; the
  tooltip names the basis. Shown as "estimating…" until `RUNTIME_MIN_SPAN_S`
  (60 s) of samples exist since the status last changed. Time to full is
  hidden above `TIME_TO_FULL_MAX_PCT` (90) because the constant-voltage tail
  makes the current-based figure meaningless there, and is optimistic below
  it.
- **Charger** (while charging) — an *estimate* of charger output. The AXP223
  has no ACIN voltage/current ADC (its IIO channels are the thermistor pin,
  battery voltage, charge/discharge current and die temperature), so the
  charger can't be measured. What can be: the power going into the pack
  (`voltage_now × current_now`), plus the system's own draw, taken live as the
  CM5's PMIC rail power times the learned system draw ratio (below):
  `Charger: ~8.4 W est. (3.2 W into pack + ~5.2 W system: CM5 rails 2.9 W ×
  1.80)`. The system takes what it needs first and the pack gets the rest, so
  under heavy load the pack share shrinks (to ~0.4 W with all four cores busy
  on the author's charger) while the total rises. Until the ratio has
  been learned, or without `vcgencmd`, the system draw is what the pack was
  supplying during the last discharge (the 5-minute average, kept across the
  plug-in): `… ~5.5 W system, from last discharge)`, which reads high when
  charging idle and low under heavy use. If neither is known yet the line says
  so.
- **Pack** — the capacity in use and where it came from: `configured`
  (`PACK_CAPACITY_MAH`), `device tree` (`charge_full_design`, 6700 mAh on the
  stock pack) or `learned`.

**Capacity learning** (`LEARN_CAPACITY`, on by default): during a discharge
session — from unplugging until plugging in — the script integrates the
measured current and compares it with how far the BMC has dropped. Once the
drop reaches `LEARN_MIN_DROP_PCT` (30 points) the effective capacity,
`mAh flowed / points dropped × 100`, is written to
`$XDG_STATE_HOME/uconsole-battery/capacity.json` (`~/.local/state/…`) and
refined for the rest of the session. It survives reboots and overrides the
configured/device-tree value, which corrects for cell ageing and for packs
nobody configured. A session is discarded if the BMC is flagged stuck at any
point, if a sample gap exceeds `MAX_SAMPLE_GAP_S` (a suspend), or if the result
is implausible (below a quarter of, or above twice, the reference and
device-tree capacities). Delete the file to forget the learned value.

### A BMC scaled for a different pack

What the learner really measures is *mAh per 100 BMC points*, and the BMC
counts against the capacity it was set up with, not against the cells that are
fitted. On the uConsole that setting matches the device tree's 6700 mAh, so
with a bigger pack the BMC still moves a point every 67 mAh and the "learned
capacity" comes out near 6700 whatever is installed. You can read the chip's
setting directly:

```
$ sudo i2cget -f -y 3 0x34 0xe0; sudo i2cget -f -y 3 0x34 0xe1
0x91
0xf9
```

Bit 7 of the first byte says a capacity is configured; the remaining 15 bits
(`0x11f9` = 4601) times 1.456 mAh give 6699 mAh.

So when `PACK_CAPACITY_MAH` is configured and the learned capacity differs
from it by more than `CAPACITY_MISMATCH_PCT` (25%), the gauge takes that as
evidence that the BMC is mis-scaled for this pack, and:

- uses the configured capacity, and only reports the learned one;
- stops displaying the BMC percentage, and shows the charge count over the
  configured capacity instead (100 at full — see below — re-anchored
  on the voltage estimate if the two drift more than `CC_REANCHOR_PCT` apart);
- stops learning curve offsets from the BMC and stops applying the ones already
  stored, since they were learned against the wrong scale;
- keeps measuring the BMC's scale, so the condition clears by itself if the
  BMC is ever reconfigured (or delete `capacity.json`).

The tooltip explains it — `Source: charge count over 12000 mAh (voltage est
81%) — BMC (reads 100%) moves 67 mAh/pt, expected 120 for this pack` and
`Pack: 12000 mAh (configured; BMC measures as 6695 mAh, learned 2026-11-22 —
not used, differs by 44%)` — and `--calibration` carries the same in
`capacity_status`. With no learned value yet there is no evidence either way,
so the BMC is trusted until the first learning session completes. Everything
else that reads the kernel `capacity` (upower, hyprlock) is still wrong in
this situation; fixing that needs the device tree's capacity changed.

## The battery service and the 3.2 V scale

From 0.7.0 a root service, `uconsole-battery.service` (`uconsole-battery
--daemon`), does all the sampling and learning. The widget only reads what the
service publishes, so learning happens whenever the system is up (TTY, login
screen, no waybar), and nothing is lost at a reboot or a brownout.

- **Sampling:** every `SAMPLE_S` (10 s), in memory. Each sample runs the same
  estimate as before and is published to `/run/uconsole-battery/status.json`
  for the widget.
- **Persisting:** `/var/lib/uconsole-battery/state.json` is written on any
  charge-status change, every `PERSIST_S` (60 s) otherwise, and at shutdown.
  The udev rule `90-uconsole-battery.rules` sends the service `SIGUSR1` on
  every power-supply change, so a plug-in or unplug is written at once.
- **Data:** all of it lives in `/var/lib/uconsole-battery/`, as JSON with a
  `"version"` field: `state.json`, `calibration.json` (curve offsets,
  resistance, system draw ratio), `capacity.json` (BMC-scale capacity) and
  `cycles.jsonl` (one line per discharge cycle, append-only). On first start
  the service imports `calibration.json` and `capacity.json` from the most
  recently updated `~/.local/state/uconsole-battery/` (where versions before
  0.7.0 kept them); after that the old files can be deleted.
- **Without the service** (stopped, or the script run from a checkout) the
  widget computes on its own, as before, with runtime state in
  `$XDG_RUNTIME_DIR`. It reads the learned data but never writes it, and the
  tooltip says `battery service not running: not learning`.

**The scale.** The board browns out at about **3.2 V** terminal voltage. That
is not the AXP223's own power-off (register 0x31 is set to 2.9 V on the
uConsole) but something downstream, so under heavier load it arrives with more
charge left. The displayed percentage therefore runs from 100 at full to **0
where the terminal would reach `CUTOFF_V` at the typical load**:

```
OCV_cut = CUTOFF_V + I_typ * R          (I_typ: 1-hour average discharge current)
cut     = SoC(OCV_cut) on the curve     (~1-3% of the cells on a CM5)
shown   = (native - cut) / (100 - cut)  (native: BMC %, charge count or estimate)
```

`I_typ` is a long-run (`LONG_TAU_S`, 1 h) average of the discharge current,
kept across charges and reboots, so the 0% point doesn't jump with every load
spike. Until it exists `I_TYP_DEFAULT_A` (1.4 A) is assumed.

**When is it full?** When the charger reports `Full`, or at the end of its
constant-voltage taper: terminal within `FULL_CV_MARGIN_V` (30 mV) of
`voltage_max`, charge current at or under `FULL_TAPER_FRAC` (10%) of
`constant_charge_current` (the AXP's own termination point, ~195 mA at the
1.95 A default), held for `FULL_HOLD_S` (2 min). On a large pack the AXP223
can keep its charging bit set for hours through that tail at a few tens of mA,
so waiting for its `Full` would leave the count short of 100 and never start
the count since full below. The tooltip then says `full` with a "charger
topping off" line; `--details` shows what the charger itself reports. It stays
full until the charger stops charging or the terminal falls
`FULL_RELEASE_V` (100 mV) below the charge voltage.

**Usable capacity, learned across cycles.** The service counts the charge
drawn since the last full charge (partial recharges count back
down, and time powered off adds nothing). If the voltage estimate moved more
than `CC_REANCHOR_PCT` (15 points) while nothing was sampling, e.g. the pack
was charged while the device was off, the count is dropped until the next
full charge rather than logging a cycle from a wrong starting point. A discharge cycle is logged to
`cycles.jsonl` when it ends:

| End | How it's detected | Usable capacity logged | Weight |
| --- | --- | --- | --- |
| Brownout at the cutoff | at the next start: the previous boot ended unclean while discharging, last voltage ≤ `CUTOFF_V + CUT_MARGIN_V` (3.35 V) | drawn since full + the unwritten tail (≤ 60 s) | 1 |
| Clean low-battery shutdown | service stopped while discharging at ≤ 10% | drawn + what the voltage says was left | 0.5 |
| Plug-in after a deep discharge | charging starts after ≥ `CYCLE_MIN_DEPTH_PCT` (50%) drawn since full | drawn + what the voltage says was left | depth × 0.5 |
| The service's own shutdown | `SHUTDOWN_ENABLE` on and the shutdown point reached (see below) | drawn since full: it ends exactly at the 0% point | 1 |

The usable capacity is the weighted mean of the last `USABLE_CYCLES` (10)
discharges, after dropping any more than `USABLE_OUTLIER_FRAC` (20%) from their
median. It's used once one weight-1 cycle, or a total weight of 1.5, is in.
From then on the percentage is the count since full over that capacity, as
long as it stays within `CC_REANCHOR_PCT` of the native figure. Before that the
usable capacity is estimated from the pack capacity and the cutoff point.
`--calibration` shows the learned value and the last five cycles; `--details`
shows the scale and the count.

**Remaining time** is the usable charge left divided by an equal blend of the
5-minute and the 1-hour average current. When the current load alone would
give a different answer by 10 minutes or more, the tooltip shows that too:
`~3h 40m left  (~2h 10m at this load)`.

Not counted: draw during boot before the service starts (~30 s, ~10 mAh).

### Low-battery shutdown (optional)

By default whatever else is set up powers the device off when the battery
runs low; on Debian that is upower, which goes by the BMC's percentage (5% by
default). With a BMC that is mis-scaled or stuck that point moves around, and
it has nothing to do with where the board actually browns out.

With `SHUTDOWN_ENABLE=true` the service does it instead, by voltage. The board
browns out when the terminal reaches `CUTOFF_V`, and a load of I pulls the
terminal I × R below the open-circuit voltage, so the service powers off once
the OCV has been at or below

```
OCV_sd = CUTOFF_V + I_peak * R + SHUTDOWN_MARGIN_V      (3.2 V + I_peak * R + 30 mV)
```

for `SHUTDOWN_HOLD_S` (30 s): the point where a load of `I_peak` would just
reach the brownout. 0% on the display moves to that point, so the widget
reads 0% when it happens.

It works in two stages. Point uConsole-sleep's CPU governor at this gauge
(below), and its low-battery governor (powersave below 15%) caps how much the
system can draw near empty. `I_peak` is then the heaviest load seen at that
stage: the highest 30-second average current below `SHUTDOWN_LOW_PCT` (15%),
the maximum over the last five discharges. Until one exists it is
`SHUTDOWN_PEAK_A` if set, else 2.0 A. Set `SHUTDOWN_PEAK_A` to a value you
measured (powersave governor, all cores busy, on battery) to override it.

When the point is reached the service logs the cycle (weight 1), then runs
`shutdown -P +1`: a wall message, and one minute to save work. `sudo shutdown
-c` aborts it, and plugging in the charger cancels it. A terminal at or below
`CUTOFF_V + EMERGENCY_MARGIN_V` (3.25 V) on two consecutive samples powers off
at once.

To switch over:

1. `/etc/uconsole-battery.conf`: `SHUTDOWN_ENABLE=true`, then
   `sudo systemctl restart uconsole-battery`.
2. `/etc/UPower/UPower.conf`: `CriticalPowerAction=Ignore` (needs
   `AllowRiskyCriticalPowerAction=true`), then `sudo systemctl restart
   upower`. upower's low-battery warnings stay; only its power-off goes.
3. `/etc/uconsole-sleep/config`:
   `CPU_BATTERY_PCT_CMD="/usr/local/bin/uconsole-battery --percent"`, then
   `sudo systemctl restart sleep-cpu-governor`.

If the service is not running, nothing powers the device off before the
hardware brownout. The unit restarts it on failure.

### Bar text

`TEXT_FORMAT` (default `{pct}%`) is a Python `str.format` string with fields
`{pct}` `{volt}` `{amps}` `{watts}` `{remaining}` `{status}`, e.g.
`TEXT_FORMAT={pct}% {volt:.2f}V` shows `61% 3.68V` in the bar. A format that
fails to render falls back to the bare percentage.

Output modes:

| Invocation | Output |
| --- | --- |
| `uconsole-battery` | waybar custom-module JSON (`text`, `alt`, `percentage`, `tooltip`, `class`) |
| `uconsole-battery --percent` | just the integer, e.g. `27` |
| `uconsole-battery --text` | `27% (discharging, ~1h 05m left)` |
| `uconsole-battery --force-voltage` | always display the voltage estimate (the original behaviour) |
| `uconsole-battery --details` | the full description: voltage, current, source, scale, usable capacity, pack, calibration, CPU |
| `uconsole-battery --calibration` | everything learned (capacity, curve offsets, resistance, system draw ratio, usable capacity, recent cycles) as JSON |
| `uconsole-battery --debug` | additionally log config overrides, state and the stuck decision to stderr (the service's notes when it is running) |
| `uconsole-battery --daemon` | run the sampler service (root; started by `uconsole-battery.service`) |

**The tooltip** sticks to live figures for using the device, one line each
with a Nerd Font glyph:

```
󰁾  52%  on battery 1h 12m
󰔟  ~3h 40m left  (~2h 10m at this load)
󰉁  5.4 W  3.78 V  -1.42 A
󰻠  Balanced (schedutil) — automatic (on AC)
uconsole-battery --details
```

While charging, the second and third lines become time to full and the charger
estimate (`󰚥  ~8.3 W in  (3.2 W to pack, ~5.1 W system)`). Warnings appear only
when they apply: service not running, BMC stuck, or a key in the user config
that only `/etc` may set. Everything else (source, voltage estimate, scale,
capacity, calibration) is in `uconsole-battery --details`.

## Wiring it into waybar

The deb ships the script and the service — waybar config is yours/ML4W-managed,
so wire it up manually. Reading the service's figures is cheap, so an
`interval` of 10 s (the service's sampling interval) is reasonable. See [`waybar-custom-uconsole-battery.jsonc`](waybar-custom-uconsole-battery.jsonc):

1. In your active config (`~/.config/waybar/config` →
   `~/.config/waybar/configs/<name>`), replace `"battery"` in the `modules-*`
   array with `"custom/uconsole-battery"`.
2. Merge the `"custom/uconsole-battery": { … }` block into that config.
3. The emitted `class` matches the built-in module's names
   (`charging`/`full`/`warning`/`critical`/`discharging`), so existing
   `#battery.warning` etc. CSS can be reused as `#custom-uconsole-battery.warning`.
   While the BMC is flagged stuck an extra `gauge-stuck` class is added, so
   `#custom-uconsole-battery.gauge-stuck { … }` can mark the fallback if you
   like. While it is mis-scaled the extra class is `bmc-mismatch` instead. A
   `cpu-manual` class is added while a CPU profile is selected by hand (see
   [CPU governor](#cpu-governor)).
4. Reload waybar.

Other consumers (e.g. `~/.config/hypr/scripts/Battery.sh`) can call
`uconsole-battery --text` instead of reading `capacity` directly.

## CPU governor

Optional, and only with [uConsole-sleep](https://github.com/syndr/uConsole-sleep)
**1.8 or newer** installed. Its `sleep-cpu-governor` service switches the CPU
governor on battery level and AC state, and the battery widget is the natural
place to see and steer that. **Without uConsole-sleep the widget is exactly
the plain battery widget**: no extra tooltip line, no menu.

### Tooltip line

The last tooltip line says which profile is in force and the service's own
reason for it. The reason comes from the service's state
(`/run/uconsole-sleep/cpu-governor.state`), never from the governor's name, so
Power save is not assumed to mean a low battery:

| Situation | Line |
| --- | --- |
| Battery under the service's low threshold | `CPU: Power save — automatic (battery below 20%)` |
| Recovering, inside the hysteresis band | `CPU: Power save — automatic (holding until 25%)` |
| Plugged in | `CPU: Balanced (schedutil) — automatic (on AC)` |
| Otherwise | `CPU: Balanced (schedutil) — automatic` |
| A profile was selected by hand | `CPU: Performance — set manually (until reboot)` |
| uConsole-sleep installed, service stopped or older than 1.8 | `CPU: Power save — governor service not running or older than 1.8` |
| uConsole-sleep not installed | no line |

Profiles carry the names the menu uses: Performance (`performance`), Balanced
(`schedutil`) and Power save (`powersave`). So in automatic mode the line also
says which of them the service has currently chosen. Any other governor is
shown by its own name.

The percentages are the service's configured thresholds, read from its state.
While a profile is selected by hand the module also gets a `cpu-manual` CSS
class, so `#custom-uconsole-battery.cpu-manual { … }` can mark that the
automatic logic is off.

### Selecting a profile

```sh
uconsole-battery --cpu-profile                    # e.g. "Balanced (schedutil) — automatic (on AC)"
uconsole-battery --set-cpu-profile performance    # or any available governor
uconsole-battery --set-cpu-profile auto           # back to the automatic logic
```

A selection is a **current-boot setting**: it survives a service restart,
suspend and plugging / unplugging, and is gone after a reboot, when the
service starts in automatic again. Nothing is written to disk.

`--set-cpu-profile` waits up to 3 s for the service to apply the change and
prints the resulting line. It exits 2 for an unknown profile and 1 when the
service is not there; every failure is also raised as a desktop notification
(`notify-send`, if installed), because a waybar menu item has no terminal to
print to. Without uConsole-sleep the message is "CPU profile control needs the
uconsole-sleep package (>= 1.8)".

### Enable the CPU profile menu

Waybar can pop up a menu when a module is clicked (`man waybar-menu`; tested
with 0.12). The package
installs the menu itself, `/usr/share/uconsole-tweaks/waybar-cpu-profile-menu.ui`
(Automatic / Performance / Balanced = `schedutil` / Power save); the module
only has to point at it:

1. Install uConsole-sleep 1.8 or newer.
2. Add the `signal`, `menu`, `menu-file` and `menu-actions` keys to the module: either
   uncomment them at the end of
   [`waybar-custom-uconsole-battery.jsonc`](waybar-custom-uconsole-battery.jsonc),
   or paste the output of `uconsole-battery --waybar-menu-snippet` into **each**
   `custom/uconsole-battery…` block of a config you already have. That command
   also says whether uConsole-sleep is detected right now. Reload waybar.

Left click then opens the menu. With the keys in place but no uConsole-sleep,
the items do nothing except raise the "needs uconsole-sleep" notification.

The keys include `"signal": 13`. Once a selection is applied,
`--set-cpu-profile` sends waybar `SIGRTMIN+13`, and a module carrying that
key re-runs at once, so the tooltip and the `cpu-manual` class do not wait
for the next `interval`. The number must not be used by another module in
your config, and a module can have only one `signal` key: if yours already
has one, or 13 is taken, set `WAYBAR_SIGNAL` in the config file to the number
to use (0 turns the refresh off) and the snippet follows it. Without the key
everything still works, one interval late.

For a waybar build without menu support, or for a keybind, there is
`uconsole-battery-profile-menu`: the same choice through `rofi` or `fuzzel`
(whichever is installed), listing every governor the service reports. Wire it
as `"on-click": "/usr/local/bin/uconsole-battery-profile-menu"`.

### For config generators

A script that generates waybar config can enable the menu exactly when it
would work, without knowing the keys:

```sh
if snippet="$(uconsole-battery --waybar-menu-snippet --if-available 2>/dev/null)"; then
    # insert "$snippet" inside the custom/uconsole-battery module block
fi
```

With `--if-available` the command prints the keys, comma-terminated so they
can go anywhere inside the block, and exits 0 **only if** uConsole-sleep and
the menu file are both installed; otherwise it prints nothing and exits 1.
Older versions of `uconsole-battery` reject the option and exit non-zero, so
the same test is safe against them.

## Configuration

Package defaults are constants at the top of the script. **Device-specific
values do not belong there** — put them in a config file instead, so they
survive reinstall and aren't baked into the package:

- `/etc/uconsole-battery.conf`: every key. The service reads only this file.
- `~/.config/uconsole-battery.conf` (`$XDG_CONFIG_HOME`): only how the widget
  shows things (`TEXT_FORMAT`, `WARNING_PCT`, `CRITICAL_PCT`,
  `WAYBAR_SIGNAL`), which win over `/etc`. Any other key there is ignored, and
  the tooltip names it. **Before 0.7.0 every key could go in the user file:
  move pack values such as `PACK_CAPACITY_MAH` to `/etc`.**

Format is `KEY=VALUE`, one per line, `#` comments. Every key is documented in
[`uconsole-battery.conf.example`](uconsole-battery.conf.example) (installed to
`/usr/share/doc/uconsole-tweaks/`). `uconsole-battery --debug` prints which
overrides were applied.

| Key | Meaning |
| --- | --- |
| `PACK_CAPACITY_MAH` | Total pack capacity. Default: unset → `charge_full_design` from sysfs (6700 mAh from the stock device tree). **Set this if you have fitted other cells**, e.g. `9000` for two 4500 mAh 21700s. Used for rule 3, the charge count and the runtime estimate until a learned value replaces it; a learned value far from it does not replace it (see `CAPACITY_MISMATCH_PCT`). |
| `R_INTERNAL_OHMS` | Pack internal resistance used to turn loaded voltage into OCV, until a learned value replaces it. Default `0.08`. Too low → pessimistic under load; too high → optimistic. |
| `MAX_IR_CORRECTION_V` | Clamp on the IR correction so a current spike can't throw the estimate off the curve. Default `0.35`. |
| `EMA_ALPHA` | Cross-invocation smoothing of the estimate (`1`=none). Default `0.5`. |
| `STUCK_FULL_MAX_EST_PCT` | Rule 1 threshold. Default `85`. |
| `STUCK_DISAGREE_PCT` | Rule 2 threshold. Default `25`. |
| `STUCK_NO_MOVE_PCT` | Rule 3 threshold, percent of `PACK_CAPACITY_MAH`. Default `4.0`. |
| `RECOVER_AGREE_PCT` | How close to the estimate a moved BMC must land to be trusted again. Default `12`. |
| `MAX_SAMPLE_GAP_S` | Cap on the time step used when integrating current. Default `300`. |
| `RUNTIME_TAU_S` | Time constant of the current average behind the runtime estimate. Default `300`. |
| `RATE_ALPHA` | EMA weight of the newest BMC move in the mAh-per-point scale. Default `0.4`. |
| `RUNTIME_MIN_SPAN_S` | Samples needed before a runtime figure is shown. Default `60`. |
| `TIME_TO_FULL_MAX_PCT` | Hide "Full in" above this. Default `90`. |
| `LEARN_CAPACITY` | Learn the effective pack capacity from discharge sessions. Default `true`. |
| `LEARN_MIN_DROP_PCT` | BMC drop required before a learned value is written. Default `30`. |
| `CAPACITY_MISMATCH_PCT` | With `PACK_CAPACITY_MAH` configured, a learned capacity further than this from it marks the BMC as mis-scaled: configured value used, BMC percentage replaced by the charge count. Default `25`. |
| `CC_REANCHOR_PCT` | Re-anchor the charge count on the voltage estimate when they differ by more than this. Default `15`. |
| `LEARN_CURVE` / `CAL_MIN_SAMPLES` / `CAL_MAX_OFFSET_PCT` | Curve-offset learning: on/off, samples per bin before use, clamp. Defaults `true` / `20` / `15`. |
| `LEARN_RESISTANCE` / `R_LEARN_MIN_DI` / `R_LEARN_MAX_DT_S` / `R_LEARN_MIN_SAMPLES` | Resistance learning: on/off, minimum current step (A), maximum sample spacing (s), steps before use. Defaults `true` / `0.3` / `90` / `10`. |
| `TEXT_FORMAT` | Bar text format, see above. Default `{pct}%`. |
| `FORCE_VOLTAGE` | `true` to always display the estimate. Default `false`. |
| `BATTERY_NAME` | Preferred power-supply name. Default `axp20x-battery`; falls back to the first `Battery`-type supply. |
| `WARNING_PCT` / `CRITICAL_PCT` | waybar state thresholds. Defaults `30` / `15`. |
| `CUTOFF_V` | Terminal voltage where the board browns out; 0% of the displayed scale. Default `3.2`. |
| `FULL_CV_MARGIN_V` / `FULL_TAPER_FRAC` / `FULL_HOLD_S` / `FULL_RELEASE_V` | Full at the end of the CV taper: margin below `voltage_max` (V), termination current as a fraction of `constant_charge_current`, hold time (s), release drop (V). Defaults `0.03` / `0.10` / `120` / `0.10`. |
| `I_TYP_DEFAULT_A` / `LONG_TAU_S` | Typical discharge current assumed until learned; time constant of the learned one. Defaults `1.4` / `3600`. |
| `SAMPLE_S` / `PERSIST_S` | Service sampling interval and disk-write interval. Defaults `10` / `60`. |
| `CUT_MARGIN_V` | How far above `CUTOFF_V` an unclean end still counts as a brownout at the cutoff. Default `0.15`. |
| `CYCLE_MIN_DEPTH_PCT` / `USABLE_CYCLES` / `USABLE_OUTLIER_FRAC` | Usable-capacity learning: depth for a plug-in cycle, cycles averaged, outlier band. Defaults `50` / `10` / `0.2`. |
| `SHUTDOWN_ENABLE` | The service powers off at the voltage shutdown point (see "Low-battery shutdown"); 0% moves there. Default `false`. |
| `SHUTDOWN_PEAK_A` / `SHUTDOWN_PEAK_FALLBACK_A` / `SHUTDOWN_LOW_PCT` | Load the shutdown point protects against: configured (A), else learned below `SHUTDOWN_LOW_PCT`, else the fallback. Defaults unset / `2.0` / `15`. |
| `SHUTDOWN_MARGIN_V` / `SHUTDOWN_HOLD_S` / `SHUTDOWN_GRACE_MIN` / `EMERGENCY_MARGIN_V` | Margin above the brownout at `I_peak` (V), time below the point before acting (s), minutes of warning, terminal margin for an immediate power-off (V). Defaults `0.03` / `30` / `1` / `0.05`. |
| `SYS_FROM_RAILS` / `SYS_RATIO_MIN_SAMPLES` | Live charger estimate from the CM5 rails; samples before the learned ratio is used. Defaults `true` / `10`. |

The `OCV_CURVE` table (per-cell open-circuit voltage → SoC) is only editable in
the script.

**Calibrating `R_INTERNAL_OHMS`:** run the bundled helper, which measures the
pack's internal resistance directly:

```sh
uconsole-battery-calibrate
```

It requires the device to be **on battery** (aborts if the charger is plugged
in). Turn the screen off and leave it alone; it samples the battery at idle,
spins every CPU core to draw a large extra current, samples again, and reports
`R = (V_idle - V_load) / (|I_load| - |I_idle|)` — the ohmic response to the
current step, with the unknown OCV cancelled out. Put the suggested value in
your config file as `R_INTERNAL_OHMS=<value>`. Run it a couple of times at
different charge levels and average if you want to be thorough.

Manual alternative: let the pack sit near-idle (screen off), note `voltage_now`
(≈ true OCV) and `current_now`, then under a known load adjust `R_INTERNAL_OHMS`
until the loaded estimate lands on that OCV.

## Accuracy caveats

The displayed number is the BMC's whenever it is judged healthy, so
normally accuracy is the chip's. While it is stuck or mis-scaled the charge count is good to
a point or two per hour given a reasonable capacity figure. The raw voltage
estimate is approximate (roughly ±10 points before curve learning kicks in),
and worst during **heavy charging**: at ~2 A charge current the IR correction
is large, so the charging estimate is the most sensitive to the resistance
value. Because the estimate is the yardstick for rules 1–2 and the anchor of
last resort, a badly wrong resistance can make a healthy BMC look stuck (or
vice versa) until the learners correct it; the tooltip shows every number so
you can sanity-check, and `--calibration` shows what has been learned.

## Requirements

- **Hardware**: uConsole with the AXP223 PMIC (`/sys/class/power_supply/axp20x-battery`).
- **Runtime**: `python3` (standard library only); systemd and udev for the
  service.
- **Optional**: uConsole-sleep ≥ 1.8 for the CPU governor line and profile
  menu; `notify-send` for their error notifications; `rofi` or `fuzzel` for
  `uconsole-battery-profile-menu`.
