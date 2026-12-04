# 1 V Ultra-Low-Power CMOS Pre-Amplifier for Baby Cry Detection (45 nm)

Transistor-level design, characterisation and verification of a **two-stage CMOS differential
pre-amplifier** in the Cadence **gpdk045 (45 nm)** kit, designed in **Cadence Virtuoso** and simulated
with **Spectre**.

Analog IC design coursework at **JUNIA ISEN**, Lille (November 2026), by
**Albert Godsmann Agor** and **Justin Owusu Afriyie Awuah**.

📄 Full report: [docs/CMOS_Preamplifier_Report.pdf](docs/CMOS_Preamplifier_Report.pdf)

<img src="figures/09-full-amplifier-schematic.png" alt="Complete two-stage amplifier schematic in Cadence Virtuoso" width="640">

## The problem

A battery-powered baby monitor uses a small microphone to pick up crying. Most of a cry's energy is
between **300 Hz and 3 kHz**, and at room distance the microphone only produces about **1–2 mV**
peak-to-peak. That is too close to the noise floor of a low-power ADC, and switching noise from the
microcontroller, radio and power rail couples onto both microphone lines at once.

The pre-amplifier therefore has to:
- **reject** noise that appears on both inputs (common-mode), and
- **boost** the difference signal by at least **300×** while using very little power.

## Results (Cadence Spectre simulation)

| Parameter | Target | Simulated | Status |
|---|---|---|---|
| Supply voltage | 0.7–1.8 V | **1.0 V** | ✅ |
| Open-loop differential gain | ≥ 300 V/V (49.5 dB) | **412 V/V (52.3 dB)** | ✅ |
| −3 dB bandwidth | ≥ 3 kHz | **13.5 MHz** | ✅ |
| CMRR | ≥ 55 dB | **56.2 dB** | ✅ |
| DC power | ≤ 300 µW | **7.65 µW** (≈ 40× below budget) | ✅ |
| Output swing | ≥ 0.5 Vpp | **0.78 Vpp** | ✅ |
| Input common-mode range | ≥ 0.40 V span | **0.53 V** (0.05–0.58 V) | ✅ |
| Active gate area | minimised | **6.75 µm²** | ✅ |

Transient check: a **1 kHz, 1 mVpp** input is amplified to **≈ 360 mVpp** without hitting either rail.

<img src="figures/17-transient-1khz-1mvpp.png" alt="Transient response: 1 mVpp input amplified to about 360 mVpp" width="640">

## Architecture

Eight transistors in three blocks, all with L = 450 nm (10 × Lmin) for higher output resistance and gain:

| Block | Function | Devices |
|---|---|---|
| 1. Current mirror | One reference current (I_REF = 1.5 µA) mirrored 1:2 to bias both stages, avoiding large on-chip resistors | Q8, Q5, Q7 (PMOS) |
| 2. Differential pair | PMOS input pair with NMOS active-load mirror: amplifies the difference, rejects common-mode noise. PMOS inputs for lower 1/f noise in the audio band | Q1, Q2 (PMOS), Q3, Q4 (NMOS) |
| 3. Common-source stage | NMOS driver with PMOS current-source load: second gain stage and wide output swing | Q6 (NMOS), Q7 (PMOS) |

Total gain is the product of the two stages: `Av = gm1·gm6·(ro2‖ro4)·(ro6‖ro7)`.

| Block 1 | Block 2 | Block 3 |
|---|---|---|
| <img src="figures/01-block1-current-mirror-schematic.png" width="260"> | <img src="figures/03-block2-differential-pair-schematic.png" width="260"> | <img src="figures/06-block3-common-source-schematic.png" width="260"> |

## The hardest part: integration

Each block worked on its own at I_REF = 1.0 µA. Once they were wired together, a small DC offset at the
output of stage 1 was multiplied by the gain of stage 2, pushing the output close to VDD and the stage-2
load out of saturation.

Raising the reference current from **1.0 µA to 1.5 µA** shifted the inter-stage bias into stage 2's active
window. A DC operating-point check then confirmed **all eight MOSFETs in saturation**.

## Verification plots

| AC gain (52.3 dB, f−3dB ≈ 13.5 MHz) | Common-mode gain (CMRR 56.2 dB) |
|---|---|
| <img src="figures/10-full-ac-gain-db.png" width="400"> | <img src="figures/12-common-mode-gain.png" width="400"> |

| DC transfer (0.78 Vpp swing) | Block 3 transfer curve and gain |
|---|---|
| <img src="figures/15-dc-transfer-output-swing.png" width="400"> | <img src="figures/08-block3-vtc-and-gain.png" width="400"> |

## Limitations and next steps

- A −0.65 mV systematic offset places the quiescent output at 0.755 V instead of mid-rail, causing slight
  compression of the upper peak. Widening Q6 slightly would centre it and could push CMRR above 60 dB.
- Add Miller compensation for closed-loop use.
- Complete the physical layout with parasitic extraction, and run PVT corner simulations.

## Tools

Cadence Virtuoso · Spectre · ViVA Calculator · gpdk045 (45 nm, 1 V core devices)
