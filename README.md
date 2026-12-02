#!/usr/bin/env python3
"""
sdm_dac_sine.py - play a low-frequency sine (or a DC level) through the
sigma-delta DAC (sdm_dac_wb) over PCIe BAR0.

Access model as rx_dma_wave.py: BAR0 is mmapped from sysfs and the Wishbone
registers are 16-bit words at  block base + 2 * word address
(e.g. iq_dma_regs at 0x1E00: REG_CTRL word 1 -> 0x1E02).

Flow:
  1. check the block ID, read the FIFO depth
  2. disable, flush, clear the underrun / overrun counters
  3. prefill the FIFO, then enable (with HOLD on underrun)
  4. every REFILL_PERIOD_S read LEVEL and top the FIFO up to full
  5. on exit (end of duration or Ctrl-C) disable and report the counters

Block base: each Wishbone strobe selects a 0x200-byte window, so
  base = strobe * 0x200  (iq_dma_regs, WB_STB_SPARE_15 -> 0x1E00;
                          sdm_dac_1,   WB_STB_SPARE_23 -> 0x2E00)

Usage examples (run as root):
  python3 sdm_dac_sine.py                                  # 100 Hz, -6 dBFS, 10 s
  python3 sdm_dac_sine.py --freq 50 --amp 0.8 --duration 60
  python3 sdm_dac_sine.py --dc 1024                        # constant level
"""

import argparse
import math
import mmap
import os
import struct
import sys
import time

# PCIe resources
BAR0_DEV = '/sys/bus/pci/devices/0000:01:00.0/resource0'

# Wishbone decode: base = strobe * 0x200
WB_STB_SPARE_23 = 23
SDM_DAC_BASE    = WB_STB_SPARE_23 * 0x200    # 0x2E00

# sdm_dac_wb word addresses (byte offset = base + 2 * word)
W_ID           = 0
W_CTRL         = 1
W_DATA         = 2
W_LEVEL        = 3
W_STATUS       = 4
W_THRESHOLD    = 5
W_UNDERRUN_CNT = 6
W_OVERRUN_CNT  = 7
W_DEPTH        = 8

ID_REV         = 0x5D01

CTRL_EN        = 1 << 0
CTRL_HOLD      = 1 << 1
CTRL_FLUSH     = 1 << 2

STAT_EMPTY     = 1 << 0
STAT_FULL      = 1 << 1
STAT_UNDERRUN  = 1 << 3
STAT_OVERRUN   = 1 << 4

# Signal format
FS_AUDIO       = 8000.0          # Hz, sample rate set by the FPGA tick
FULL_SCALE     = 4096            # 13-bit signed: -4096 .. +4095
SAMPLE_MIN     = -4096
SAMPLE_MAX     = 4095
V_MID          = 1.65            # V, PDM output mid level (3.3 V / 2)

REFILL_PERIOD_S = 0.02           # 20 ms between refills (160 samples at 8 kHz)
REPORT_PERIOD_S = 1.0


class Mmio:
    def __init__(self, path):
        self.fd = os.open(path, os.O_RDWR | os.O_SYNC)
        self.m = mmap.mmap(self.fd, 0x10000, mmap.MAP_SHARED, mmap.PROT_READ | mmap.PROT_WRITE)
    def rd16(self, o): return struct.unpack_from('<H', self.m, o)[0]
    def wr16(self, o, v): struct.pack_into('<H', self.m, o, v & 0xffff)


class SdmDac:
    """Register access to one sdm_dac_wb block at a BAR0 byte offset."""
    def __init__(self, bar, base):
        self.bar = bar
        self.base = base
    def rd(self, word): return self.bar.rd16(self.base + 2 * word)
    def wr(self, word, v): self.bar.wr16(self.base + 2 * word, v)


class SineSource:
    """Phase-continuous 13-bit sine (or constant) at FS_AUDIO."""
    def __init__(self, freq, amp, dc=None):
        self.freq = freq
        self.amp = amp
        self.dc = dc
        self.n = 0
    def next(self):
        if self.dc is not None:
            v = self.dc
        else:
            v = round(self.amp * FULL_SCALE * math.sin(2.0 * math.pi * self.freq * self.n / FS_AUDIO))
            self.n += 1
        return max(SAMPLE_MIN, min(SAMPLE_MAX, v))


def sallen_key_gain(f, fc):
    """|H(f)| of a 2nd-order Butterworth low-pass with cutoff fc."""
    return 1.0 / math.sqrt(1.0 + (f / fc) ** 4)


def fill(dac, src, depth):
    """Top the FIFO up to full. Returns the number of samples written."""
    level = dac.rd(W_LEVEL)
    n = max(0, depth - level)
    for _ in range(n):
        dac.wr(W_DATA, src.next())
    return n


def parse_args():
    p = argparse.ArgumentParser(description='Sine / DC output through the sigma-delta DAC over BAR0')
    p.add_argument('--base', type=lambda s: int(s, 0), default=SDM_DAC_BASE,
                   help=f'byte offset of sdm_dac_wb in BAR0 (default 0x{SDM_DAC_BASE:X}, strobe 23)')
    p.add_argument('--freq', type=float, default=100.0, help='sine frequency in Hz (default 100)')
    p.add_argument('--amp', type=float, default=0.5,
                   help='amplitude as a fraction of full scale, 0..1 (default 0.5 = -6 dBFS)')
    p.add_argument('--dc', type=int, default=None,
                   help='output a constant 13-bit code (-4096..4095) instead of a sine')
    p.add_argument('--duration', type=float, default=10.0, help='seconds, 0 = until Ctrl-C (default 10)')
    p.add_argument('--fc', type=float, default=300.0,
                   help='reconstruction filter cutoff in Hz, for the expected-level printout (default 300)')
    p.add_argument('--no-hold', action='store_true', help='output 0 on underrun instead of holding the last sample')
    return p.parse_args()


def main():
    args = parse_args()
    if args.dc is None and not 0.0 < args.amp <= 1.0:
        sys.exit('--amp must be in (0, 1]')
    if args.dc is None and args.freq >= FS_AUDIO / 2:
        sys.exit(f'--freq must be below {FS_AUDIO / 2:.0f} Hz')

    bar0 = Mmio(BAR0_DEV)
    dac = SdmDac(bar0, args.base)

    ident = dac.rd(W_ID)
    if ident != ID_REV:
        sys.exit(f'ID mismatch at base 0x{args.base:X}: read 0x{ident:04X}, expected 0x{ID_REV:04X}')
    depth = dac.rd(W_DEPTH)
    print(f'sdm_dac_wb at BAR0+0x{args.base:X}, ID 0x{ident:04X}, FIFO depth {depth}')

    src = SineSource(args.freq, args.amp, args.dc)
    if args.dc is None:
        g = sallen_key_gain(args.freq, args.fc)
        print(f'Sine {args.freq:.1f} Hz at {20 * math.log10(args.amp):.1f} dBFS; '
              f'expected at the filter output ({args.fc:.0f} Hz cutoff): '
              f'{2 * V_MID * args.amp * g:.3f} V pk-pk around {V_MID:.2f} V')
    else:
        print(f'DC code {args.dc}; expected output {V_MID * (1 + args.dc / FULL_SCALE):.4f} V')

    # Disable, flush, clear counters
    dac.wr(W_CTRL, 0)
    dac.wr(W_CTRL, CTRL_FLUSH)
    dac.wr(W_UNDERRUN_CNT, 0)
    dac.wr(W_OVERRUN_CNT, 0)

    # Prefill, then enable
    n_written = fill(dac, src, depth)
    ctrl = CTRL_EN | (0 if args.no_hold else CTRL_HOLD)
    dac.wr(W_CTRL, ctrl)
    print(f'Prefilled {n_written} samples, enabled (CTRL=0x{ctrl:X})')

    t_start = time.time()
    t_report = t_start + REPORT_PERIOD_S
    try:
        while args.duration == 0 or time.time() - t_start < args.duration:
            time.sleep(REFILL_PERIOD_S)
            n_written += fill(dac, src, depth)
            if time.time() >= t_report:
                t_report += REPORT_PERIOD_S
                print(f'  t={time.time() - t_start:6.1f} s  level={dac.rd(W_LEVEL):5d}  '
                      f'written={n_written:8d}  underrun={dac.rd(W_UNDERRUN_CNT)}  '
                      f'overrun={dac.rd(W_OVERRUN_CNT)}')
    except KeyboardInterrupt:
        print('Interrupted')
    finally:
        dac.wr(W_CTRL, 0)   # disabled: modulator input 0, output idles at mid-scale

    underrun = dac.rd(W_UNDERRUN_CNT)
    overrun = dac.rd(W_OVERRUN_CNT)
    print(f'Stopped. Samples written {n_written}, underrun {underrun}, overrun {overrun}')
    print(('PASS' if underrun == 0 and overrun == 0 else 'FAIL') + ' (no underrun / overrun)')
    return 0 if underrun == 0 and overrun == 0 else 2


if __name__ == '__main__':
    sys.exit(main())
















# XADC and Sigma-Delta DAC: Channels, Rates and Register Maps

## Legacy converters on the current schematic

- **DAC5311 (tracking supply control):** supplied from +2.5 V, which is also its reference, so the output is 0–2.5 V in 256 steps of about 9.8 mV. It feeds a 3rd-order Sallen-Key low-pass filter, −3 dB at 300 Hz, unity gain (R138/R139/R140 10 kΩ, C181 100 nF, C178 220 nF, C182 10 nF, OPA170), which drives `TPR_CONTROL` as a balanced pair with the return terminated at the op-amp.
- **ADS7868 #1 (RF input level):** `RF_INPUT_POWER` through a 10 kΩ / 10 kΩ divider with 100 nF (halved and filtered), reference +2.5 V.
- **ADS7868 #2 (tracking supply load current):** `TPR_LOAD_CURRENT` through a 3rd-order Sallen-Key anti-alias filter, −3 dB at 3 kHz (OPA170), reference +2.5 V.
- **AMC7891 / LMP92018 (BIT monitoring and general I/O):** all 8 analogue inputs used (0–2.5 V or 5 V: TXRF, PA, TPR, AIR and VRR temperatures, `DC_VIN_MONITOR` = DC input ÷ 11, forward and reverse power detect); 12 GPIOs (enables, shutdowns, fault inputs) plus `-15V_DETECT`. `DACOUT0` drives `REF_FREQ_TRIM` through an OPA170 stage (10-bit, 2.93 mV steps); DACOUT1–3 go to test points only.

---

## XADC

### How it works

The Artix-7 has **one** 12-bit ADC. A switch called the sequencer connects each input to the ADC in turn, converts it, then moves to the next. Because every channel shares the same converter, the more channels in the sequence, the less often each one is sampled.

### Number of channels

| Channel type | Number | Notes |
|---|---|---|
| Dedicated input VP/VN | 1 | Always available |
| Auxiliary inputs VAUX0–VAUX15 | up to 16 | Each uses a pair of FPGA pins; the AX7103 header brings out only VAUX0 and VAUX9 |
| Internal: die temperature, VCCINT, VCCAUX, VCCBRAM | 4 | No pins needed |
| Calibration | 1 | Recommended to keep in the sequence |

Up to **17 external channels** on a custom board, **3 on the AX7103**.

**Input range:** each input measures 0 to 1 V (unipolar). Signals of 0–2.5 V or 0–5 V need a resistor divider in front (for example ÷2.5 for 0–2.5 V).

### Sample rate against number of channels

One conversion takes 26 ADC clock cycles. With the 80 MHz system clock the ADC clock is 80 / 4 = 20 MHz, so the XADC performs about **769 000 conversions per second in total**, shared between the channels:

**Sample rate per channel = 769 000 ÷ number of entries in the sequence**

| Entries in sequence | Per channel, no averaging | Per channel, 16× averaging |
|---|---|---|
| 2 | 385 kS/s | 24 kS/s |
| 4 | 192 kS/s | 12 kS/s |
| 8 (current design: 3 external + 4 internal + calibration) | 96 kS/s | 6 kS/s |
| 12 | 64 kS/s | 4 kS/s |
| 16 | 48 kS/s | 3 kS/s |
| 22 (17 external + 4 internal + calibration) | 35 kS/s | 2.2 kS/s |

- Averaging (16, 64 or 256 conversions) lowers noise but divides the update rate by the same factor.
- The XADC maximum of 1 MS/s needs a 26 MHz ADC clock (for example from 104 MHz). At 80 MHz the total is 769 kS/s.
- The legacy inputs (two ADS7868 signals and the 8 AMC/LMP inputs, plus temperature and calibration) make about 12 entries: 64 kS/s per channel. The load-current input is limited to 3 kHz by its anti-alias filter and needs only about 10 kS/s; temperatures and supply monitors need far less.

### Register map (`xadc_reader_wb`)

BAR0 byte address = strobe × 0x200 + 2 × word address. All registers are read-only.

| Word | Name | Contents |
|---|---|---|
| 0 | REG_ID | 0xAD01 |
| 1 | REG_STATUS | bit 0: ADC busy |
| 2 | REG_SEQ_COUNT | completed sequence passes (wraps) |
| 3 | REG_VPVN | VP/VN reading |
| 4 | REG_VAUX0 | VAUX0 reading |
| 5 | REG_VAUX9 | VAUX9 reading |
| 6 | REG_TEMP | die temperature |
| 7 | REG_VCCINT | VCCINT |
| 8 | REG_VCCAUX | VCCAUX |
| 9 | REG_VCCBRAM | VCCBRAM |

Each reading is 16 bits with the 12-bit result in bits 15:4 (`code = reading >> 4`):

- External inputs: V = code / 4096 × 1.0 V
- Temperature: °C = code × 503.975 / 4096 − 273.15
- Supplies: V = code / 4096 × 3.0 V

Writes are ignored; unused addresses read 0x0000.

> Note: `xadc_wb_pkg.vhd` still sets a 4-bit block address; it must be 8 to match `design_constants` before the block is connected to the bus.

---

## Sigma-delta DAC

### How it works

Each DAC output is one FPGA pin switching between 0 and 3.3 V at 5 MHz. The modulator chooses the pattern of ones and zeros so that its average equals the wanted voltage. An analogue low-pass filter after the pin removes the switching and leaves that average.

### Number of channels

Unlike the XADC, nothing is shared: each output has its own modulator, so **adding outputs does not slow the others down**. Each output costs one FPGA pin, a small amount of logic (modulator and registers, plus one block RAM if it streams through a FIFO), and its own analogue filter.

### Sample rate and signal frequency

| Setting | Value |
|---|---|
| Switching (PDM) rate | 5 MHz |
| Sample rate (new value taken from the FIFO) | 8 kHz |
| Resolution | 13-bit samples, about 12 bits effective in the audio band |
| Highest useful signal frequency | set by the analogue filter |

Through the existing 300 Hz filter on `TPR_CONTROL` (assuming a Butterworth response): flat within 0.1 dB up to about 160 Hz, 1 dB down at about 240 Hz, 3 dB down at 300 Hz. Voice-band output (up to 3.4 kHz) needs a different filter plus the interpolator or a switched-capacitor filter.

### Replacing the DAC5311

- **Connection:** the FPGA pin drives R138 directly in place of the DAC5311 VOUT. R138 with C181 (10 kΩ / 100 nF) is a passive first stage that keeps the 5 MHz edges away from the op-amp; the rest of the Sallen-Key filter is unchanged.
- **Output range:** the PDM pin swings 0–3.3 V, the DAC5311 0–2.5 V. To keep 0–2.5 V at `TPR_CONTROL`, limit the codes to −4096 … +2110: about 6200 steps of 0.4 mV, much finer than the DAC5311's 9.8 mV. Alternatively, scale with a resistor divider.
- **Accuracy reference:** the output follows the FPGA 3.3 V I/O supply instead of the 2.5 V reference.
- **Ripple:** negligible after a 3rd-order 300 Hz filter.
- **Settling:** a few milliseconds, against microseconds for the DAC5311; fine for a slowly changing control voltage.

### Register map (`sdm_dac_wb`, strobe 23, base 0x2E00)

| Word | BAR0 | Name | Access | Contents |
|---|---|---|---|---|
| 0 | 0x2E00 | REG_ID | R | 0x5D01 |
| 1 | 0x2E02 | REG_CTRL | R/W | bit 0 EN (enable output), bit 1 HOLD (on underrun keep the last sample, else 0), bit 2 FLUSH (write 1 to empty the FIFO) |
| 2 | 0x2E04 | REG_DATA | W / R | write: add one 13-bit signed sample to the FIFO; read: sample currently being played |
| 3 | 0x2E06 | REG_LEVEL | R | samples waiting in the FIFO |
| 4 | 0x2E08 | REG_STATUS | R | bit 0 empty, 1 full, 2 below threshold, 3 underrun seen, 4 overrun seen |
| 5 | 0x2E0A | REG_THRESHOLD | R/W | `IRQ_LEVEL_O` high while enabled and the level is below this (default 512) |
| 6 | 0x2E0C | REG_UNDERRUN_CNT | R, write clears | sample periods that found the FIFO empty |
| 7 | 0x2E0E | REG_OVERRUN_CNT | R, write clears | samples lost because the FIFO was full |
| 8 | 0x2E10 | REG_DEPTH | R | FIFO size (1024) |

Output voltage before the filter: V = 1.65 V × (1 + sample / 4096), for samples from −4096 to +4095. Unused addresses read 0x0000.











XADC IP

Added xadc_reader_wb: a Wishbone block that reads analogue voltages through the Artix-7 XADC (one 12-bit ADC shared by all channels through its sequencer). It currently samples VP/VN, VAUX0 and VAUX9 (the three pairs on the AX7103 header) plus die temperature, VCCINT, VCCAUX and VCCBRAM. Each reading is available on its own 16-bit port and in a read-only register (ID 0xAD01).

Input range 0–1 V per channel, so existing 0–2.5 V / 5 V signals need dividers.
Sample rate is shared: about 769 kS/s in total at 80 MHz, divided by the number of channels in the sequence (96 kS/s per channel with the current 8 entries, 6 kS/s with 16× averaging).
Up to 17 external channels on a custom board; enough rate to cover the ADS7868 and AMC7891/LMP92018 inputs.
Verified in simulation only (GHDL/Verilator with a model of the XADC); xsim and hardware still to do. The block address width still needs updating to 8 bits to match design_constants.

Sigma-delta DAC

Added sdm_dac_wb on Wishbone strobe 23 (BAR0 0x2E00): a sigma-delta DAC built around the existing HLS 2nd-order CIFB modulator (packaged IP from cifb_sigma_delta). Samples (13-bit signed) are written over Wishbone into a 1024-deep FIFO and played at 8 kHz. The modulator outputs a 5 MHz 1-bit stream on one pin, and an external low-pass filter turns it into an analogue voltage.

Registers: ID (0x5D01), control (enable, hold on underrun, flush), data, FIFO level, status, threshold, underrun/overrun counters, depth.
Python test script sdm_dac_sine.py streams a sine or a DC level over BAR0 and reports underruns and overruns.
Candidate replacement for the DAC5311: the pin can drive the existing 300 Hz Sallen-Key filter on TPR_CONTROL directly, with finer resolution than 8 bits; accuracy then follows the 3.3 V I/O supply.
Verified in simulation only (GHDL/Verilator with a bit-exact model of the HLS core, plus an RC filter model); xsim and hardware still to do. Check that INVERT_RESET on the IP matches design_constants.










    
