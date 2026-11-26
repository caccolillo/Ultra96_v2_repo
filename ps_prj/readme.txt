
# Sigma-Delta DAC Evaluation: Estimate, Tests, Benefits and Risks

## Context

A PHYTEC phyCORE-AM64x (Linux on the A53, Zephyr) communicates with an ALINX AX7103 (Artix-7) over PCIe Gen2. BAR0 reaches an AXI4-Lite to Wishbone bridge.

The evaluation looks at replacing the legacy off-the-shelf DAC functions with an FPGA sigma-delta DAC built around the existing HLS 2nd-order CIFB modulator:

- TLV320AIC3204 playback path
- DAC5311 8-bit DAC

No DO-254.

## Estimate

| # | Work package | Effort |
|---|---|---|
| A | Audio DAC bring-up: integrate on the Wishbone bridge, xsim with the HLS IP, bitstream, Python streaming driver over BAR0, first hardware test | 3.5–4 days |
| B | Static DC DAC mode (direct value register, no FIFO) to replace the DAC5311, with testbench | 1–1.5 days |
| C | ×25 interpolator for audio (8 kHz to 200 kHz), with testbench and `sinad.py` image check | 4–4.5 days |
| D | HLS integrator saturation fix and re-verification | 0.5 day |
| E | Reconstruction filters, quick estimate (see Reconstruction Filters) | 0.5–1 day |
| F | Bench characterisation | 2.5–3 days |
| | **Total** | **about 12–14.5 days** |
| | Minimal evaluation (A, B, DC part of F) | about 6–7 days |
| | In-depth filter evaluation, in place of the quick estimate | add about 1.5–2 days |

### Fallback if BAR0 streaming is not sufficient

Audio samples move to an additional XDMA H2C channel (descriptor-based DMA). Control and status registers stay on BAR0.

| Work package | Effort |
|---|---|
| Enable the extra H2C channel in the XDMA configuration, wire its AXI-Stream to the DAC block | 0.5 day |
| AXI-Stream sample input on `sdm_dac_wb`, with backpressure from the FIFO | 0.5–1 day |
| Testbench: AXI-Stream master, backpressure and underrun cases | 0.5–1 day |
| Linux: XDMA driver on the AM64x, Python block-write streaming | 1 day |
| **Total** | **about 2.5–3.5 days** |

With the fallback: about 14.5–18 days in total, or about 8.5–10.5 days for the minimal evaluation.

## Reconstruction Filters

The 1-bit PDM output needs an external low-pass filter to turn it back into an analogue voltage. The filter has to suppress the modulator's shaped quantisation noise, which rises at 40 dB/decade above the audio band, and, for audio, the images of the sample rate.

### Requirements per output

| Output | Requirement | Candidate filter |
|---|---|---|
| Audio, with ×25 interpolator | Flat to 3.4 kHz; images move to around 200 kHz | Passive 2-stage RC with a corner of about 10 kHz (e.g. 1 kΩ / 10 nF, 1 kΩ / 3.3 nF), followed by a buffer or headphone amplifier |
| Audio, without interpolator | Flat to 3.4 kHz, strong attenuation from 4.6 kHz (lowest image of the 8 kHz rate) | 6th-order elliptic or Chebyshev active filter |
| DC (DAC5311 replacement) | Ripple well below one 8-bit step (about 13 mV at 3.3 V); settling acceptable for the control loop | Same 2-stage RC (about 1 mV rms ripple, about 130 µs settling), or a lower corner for less ripple at the cost of settling time; buffer if loaded |

Results from simulation so far, using the 2-stage RC above with no load and no interpolator:
- Audio: 76 dB SINAD in the 300–3400 Hz band at −6 dBFS. Images at 7 and 9 kHz only 18–21 dB below the tone. PDM noise 31 dB down at 20–100 kHz, 53 dB down above 100 kHz.
- DC: mean output within about 0.4 mV of ideal, ripple about 1 mV rms (7 mV peak-to-peak), nothing measurable below 20 kHz.

### Evaluation options

**Quick estimate (0.5–1 day)**
- RC model in the SV testbench (component values as parameters), `vout_data.txt` into `sinad.py`.
- `pdm_output.pwl` into LTspice with the candidate filter.
- Extend `sinad.py` to report images and out-of-band noise as well as in-band SINAD.
- Breadboard the passive RC and check DC level, ripple and a tone on a scope.
- Gives: in-band SINAD, image and ripple levels, settling time, for ideal components and no load.

**In-depth (2–3 days)**
- Active filter and output stage design (buffer, headphone amplifier, DC-blocking capacitor), including op-amp noise, distortion and supply rejection.
- LTspice Monte Carlo over component tolerances and temperature.
- Real loads: headset impedance for audio, the DAC5311's original load for DC.
- Bench measurement: audio analyser, or a high-resolution ADC capture into `sinad.py`, covering THD+N, frequency response and out-of-band content up to 1 MHz.
- Gives: performance with real parts and loads, tolerance margins, and a filter ready for a board design.

## Tests

### Simulation

- Existing SV testbench: registers, FIFO, underrun and overrun, RC filter model, `vout_data.txt` for `sinad.py`
- Testbench for the static DC mode
- AXI-Stream and backpressure cases, if the DMA fallback is used
- HLS C simulation and co-simulation after the saturation fix
- LTspice Monte Carlo on the output filters for component tolerances

### DC output (DAC5311 replacement)

- Linearity, by sweeping codes and measuring with a precision DMM
- Gain and offset error
- Ripple and its spectrum
- Settling time
- Load regulation
- Drift with temperature and with the I/O supply (VCCO)

### Audio

- SINAD, THD+N and ENOB at several levels and tones
- Frequency response over 300–3400 Hz
- Images and out-of-band noise up to at least 100 kHz
- Idle tones at low level and silence
- Clicks or pops on enable, disable and underrun
- Crosstalk between the audio and DC outputs

### System

- Long streaming runs (hours) over PCIe, BAR0 or DMA, watching the underrun and overrun counters and the A53 CPU load
- Temperature sweep
- EMC pre-scan for the 5 MHz PDM switching against the product's emission limits

## Obsolescence

Status checked on 26 November 2026:

| Part | Status | Notes |
|---|---|---|
| TLV320AIC3204 | Active | TI lists a newer alternative, TAC5112: same function, different pinout (not a drop-in replacement) |
| DAC5311 | Active | TI lists a newer alternative, DAC43701: same function, different pinout (not a drop-in replacement) |
| Artix-7 (AX7103 FPGA) | Active | AMD has extended the 7 series lifecycle through 2040 |

- **Current risk for the legacy parts is low to moderate:** neither is end-of-life, but TI already points new designs elsewhere. If either moves to NRND or obsolete, the successors need a board change and new drivers.
- **With the sigma-delta approach,** the DAC function depends only on the Artix-7, which the system already uses and which is supported through 2040, plus generic passives and op-amps available from several manufacturers.
- **The modulator is portable:** it is HLS/HDL, so it moves to a future FPGA with a re-synthesis instead of a hardware redesign.
- **Tool version lock:** the flow is built on Vivado and Vitis HLS 2023.1. Archive the generated RTL and packaged IP with each release, so a later tool version does not silently change the modulator.

Sources: [TI DAC5311](https://www.ti.com/product/DAC5311), [TI TLV320AIC3204](https://www.ti.com/product/TLV320AIC3204), [AMD lifecycle extension](https://www.amd.com/en/blogs/2024/amd-supports-new-long-lifecycle-fpga-designs-thro.html)

## Benefits

- **Fewer parts to buy and qualify:** dedicated DAC ICs replaced by FPGA logic plus generic RCs and op-amps, lowering obsolescence and sourcing risk (see Obsolescence).
- **One software interface:** BAR0 registers, optionally with one DMA channel, in place of separate SPI, I²C and I²S drivers.
- **Configurable in firmware:** resolution against bandwidth, sample rate and filtering. An extra output costs one pin and an RC.
- **Inherently linear and monotonic:** a 1-bit DAC has no mismatched internal elements, which suits DC control outputs.
- **Reuse:** one modulator, wrapper, testbench and analysis flow for both the audio and the DC output.
- **With the DMA fallback:** no overruns by design, low CPU load, and good tolerance of Linux scheduling jitter.

## Problems and Risks

- **Accuracy depends on the I/O supply:** the output level follows VCCO and the FPGA driver's behaviour. Precise outputs need a clean reference or a re-clocking gate.
- **Lower audio performance:** about 76 dB in the voice band against the codec's 100 dB. Needs the interpolator and an external headphone amplifier.
- **External analogue still needed:** an RC filter and a buffer for the DC output, which may not be smaller than the SC70 DAC5311.
- **EMC:** the 5 MHz switching edges need careful layout and controlled slew rate.
- **Known fixes:** the HLS integrator wrap, and Python timing jitter for audio over BAR0, which the FIFO mitigates but needs a long-run test.
- **DMA fallback:** the XDMA driver has to work on the AM64x kernel, and the extra channel has to coexist with the legacy design's DMA traffic. Its bandwidth (16 kB/s) is negligible.
