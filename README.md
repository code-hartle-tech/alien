<div align="center">

<img src="assets/tech.hartle.Alien.gif" width="150" alt="Alien">

# Alien

**Take control of your Acer Predator. On Linux. Properly.**

Fans, keyboard lighting, cooling, telemetry, per-game profiles — no Windows, no vendor software.

[![Badge Release]][Release] [![Badge Licence]][Licence] ![Badge Linux] ![Badge Rust]

<img src="docs/media/demo/alien-demo.gif" width="900" alt="Alien walking through its dashboard, fan control, lighting, performance and about screens">

<sub>Dashboard · Fan control · Lighting · Performance · About — a live Predator Helios 300, nothing staged.</sub>

---

**[<kbd> <br> Install <br> </kbd>][Install]**
**[<kbd> <br> Docs <br> </kbd>][Docs]**
**[<kbd> <br> Reverse engineering <br> </kbd>][Ghost]**
**[<kbd> <br> My model? <br> </kbd>][Models]**

---

### Install it in one line

</div>

```sh
curl -fsSL https://alien.hartle.tech/install.sh | sh
```

<div align="center">
<sub>Debian · Ubuntu · Mint · Fedora · Arch · NixOS — picks your package, installs the service, tells you what to do next.<br>
<a href="docs/install.md">Every other way to install →</a></sub>

<!-- funding:begin -->
<p align="center"><strong>Free, and it stays free.</strong> If it saved you an afternoon, this is where you can say so:</p>
<p align="center"><sub><b>On a platform</b></sub></p>
<p align="center">
  <a href="https://github.com/sponsors/code-hartle-tech"><img alt="Sponsor" src="assets/badges/sponsor.svg"></a>
  <a href="https://patreon.com/HARTLETECH"><img alt="Patreon" src="assets/badges/patreon.svg"></a>
  <a href="https://liberapay.com/hartle.tech/donate"><img alt="Liberapay" src="assets/badges/liberapay.svg"></a>
  <a href="https://ko-fi.com/hartletech"><img alt="Ko-fi" src="assets/badges/kofi.svg"></a>
</p>
<p align="center"><sub><b>Direct — HARTLE.TECH accounts</b></sub></p>
<p align="center">
  <a href="https://wise.com/pay/business/hartletechunipessoallda"><img alt="Wise" src="assets/badges/wise.svg"></a>
  <a href="https://paypal.me/hartletech"><img alt="PayPal" src="assets/badges/paypal.svg"></a>
  <a href="https://buy.stripe.com/5kQ8wR3Wm1sjbKW15E9fW01"><img alt="Stripe" src="assets/badges/stripe.svg"></a>
</p>
<!-- funding:end -->

</div>

## Acer never shipped this for Linux

PredatorSense exists on Windows. On Linux you get a laptop whose fans, keyboard
and thermal behaviour are entirely out of your hands. **Alien is that missing
control panel** — it speaks the real Acer gaming-WMI protocol, [recovered by
reverse-engineering PredatorSense itself][Ghost], so the firmware treats it
exactly like the vendor tool.

## What Alien does

- 🌀 **Fans that actually respond** — firmware-auto, maximum, per-fan duty, and independent per-fan modes
- 🔥 **+61.8% sustained throughput** — off the stock curve the CPU holds 2406 MHz instead of 1446. [How it was measured →][Evidence]
- 🌡️ **A real cooling curve** — hysteresis, dwell timers, critical latch. PredatorSense's "Custom" is fixed percentages
- 💡 **Four-zone lighting** — colour, brightness, Breathing, Wave, Zoom, Shifting, Neon, read back per zone
- 🎮 **Game profiles that survive a crash** — the baseline hits disk *before* the hardware is touched, even on `SIGKILL`
- 🔍 **Tells you why it's slow** — `alien limiters` reports which cap is binding. No other tool does, on either OS
- 📊 **Honest telemetry** — five sensors, both fan RPMs, live clocks, ground-truthed against the kernel and `nvidia-smi`
- 🖥 **Three frontends, one protocol** — desktop app, terminal UI that works over SSH, scriptable CLI with JSON

## Alien vs PredatorSense

Written to be checkable. Where Alien is behind, it says so.

<div align="center">

| | PredatorSense<br><sub>Windows</sub> | **Alien**<br><sub>Linux</sub> |
|---|:---:|:---:|
| Runs on Linux | ❌ | ✅ |
| Fan auto / max / per-fan duty | ✅ | ✅ |
| **Independent per-fan modes** | ❌ | ✅ |
| **Temperature curve with hysteresis** | ❌ | ✅ |
| Four-zone lighting + effects | ✅ | ✅ |
| **Profile survives a crash or `SIGKILL`** | ❌ | ✅ |
| **Reports which limiter is binding** | ❌ | ✅ |
| **Scriptable CLI + JSON, and a TUI over SSH** | ❌ | ✅ |
| **Reports what your model really supports** | ❌ <sub>ships dead controls</sub> | ✅ |

<sub>Full breakdown — including the gaps, facer and Linuwu-Sense: <a href="docs/parity.md">docs/parity.md</a></sub>

</div>

## See it

<div align="center">

<img src="docs/media/screenshots/alien-gui-dashboard.png" width="880" alt="Alien dashboard — five sensors, both fan RPMs, live history and profiles">

<table>
<tr>
<td width="50%"><img src="docs/media/screenshots/alien-gui-fans.png" alt="Fan control"></td>
<td width="50%"><img src="docs/media/screenshots/alien-gui-lighting.png" alt="Lighting"></td>
</tr>
<tr>
<td align="center"><sub><b>Fan control</b> — modes, per-fan duty, live RPM</sub></td>
<td align="center"><sub><b>Lighting</b> — four zones, six effects</sub></td>
</tr>
</table>

<img src="docs/media/demo/alien-tui-demo.gif" width="880" alt="The Alien terminal UI updating live over SSH">

<sub><b>And the same thing over SSH</b> — <code>ssh gaming-laptop alien-tui</code>. Live gauges, both fan RPMs and rolling history, in 80 columns.<br>
<a href="docs/media/README.md">Full-resolution screens and the media kit →</a></sub>

</div>

## 🛸 Does it work on my machine?

**One machine is live-verified** — Predator Helios 300 PH315-53. Eighteen more
are mapped from the vendor's own plug-ins and need hardware receipts.

Alien is model-gated on purpose: it refuses what it cannot prove, so a model
stays *candidate* until a real machine reports in. **That is fixable, and you
can fix it** — run `alien doctor` (it writes nothing) and paste the output into
a [hardware support request][Support]. You get a test build, and a confirmed
model ships enabled for everyone else who owns one.

**[→ Request support for your model][Support]** · [Model catalog][Models]

## Docs

| | |
|---|---|
| 📥 [Install][Install] | Every path, and what to run after |
| 👻 [**Ghost in the firmware**][Ghost] | How PredatorSense was reverse-engineered |
| 🔧 [Firmware catalog][Firmware] | What each Acer BIOS actually ships — and why "2.04 relocks undervolting" is false |
| 📐 [Protocol notes][Docs] | WMI, ACPI, lighting and GPU-mode mappings |
| 🔬 [Evidence][Evidence] | What's proven, what isn't, and three controls that measured *worse* than nothing |
| ⚖️ [Parity][Parity] | Against PredatorSense, facer and Linuwu-Sense |
| 📦 [Packaging](packaging/README.md) · 🔒 [Security](SECURITY.md) · 🤝 [Contributing](CONTRIBUTING.md) | |

---

<div align="center">

<sub>GPL-2.0-or-later · © HARTLE.TECH · <a href="mailto:contact@hartle.tech">contact@hartle.tech</a><br>
An independent interoperability project, not affiliated with or endorsed by Acer.<br>
No Acer software, artwork, firmware or binaries are distributed here — see <a href="NOTICE">NOTICE</a>.</sub>

</div>

<!-------------------------------- Links -------------------------------->

[Release]: https://github.com/code-hartle-tech/alien/releases/latest
[Licence]: LICENSE
[Support]: https://github.com/code-hartle-tech/alien/issues/new?template=hardware-support.yml

[Install]: docs/install.md
[Docs]: docs/protocol.md
[Ghost]: docs/reverse-engineering-predatorsense.md
[Firmware]: docs/firmware-catalog.md
[Evidence]: docs/evidence.md
[Parity]: docs/parity.md
[Models]: docs/model-compatibility.md

<!-------------------------------- Badges ------------------------------->

[Badge Release]: https://img.shields.io/github/v/release/code-hartle-tech/alien?style=for-the-badge&color=3fe86c&labelColor=0b0f10
[Badge Licence]: https://img.shields.io/badge/GPL--2.0+-3fe86c?style=for-the-badge&labelColor=0b0f10
[Badge Linux]: https://img.shields.io/badge/Linux-x86__64-ffb000?style=for-the-badge&logo=linux&logoColor=white&labelColor=0b0f10
[Badge Rust]: https://img.shields.io/badge/Rust-53d8ff?style=for-the-badge&logo=rust&logoColor=white&labelColor=0b0f10
