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
| C | ×25 interpolator for audio (8 kHz to 200 kHz), with testbench and `sinad.py` image check (or about 1.5–2 days for the switched-capacitor filter route instead, see Audio routes compared) | 4–4.5 days |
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
| Audio, without interpolator | Flat to 3.4 kHz, strong attenuation from 4.6 kHz (lowest image of the 8 kHz rate) | 8th-order elliptic switched-capacitor filter (e.g. MAX7407) clocked by the FPGA, or a 6th-order elliptic or Chebyshev discrete active filter |
| DC (DAC5311 replacement) | Ripple well below one 8-bit step (about 13 mV at 3.3 V); settling acceptable for the control loop | Same 2-stage RC (about 1 mV rms ripple, about 130 µs settling), or a lower corner for less ripple at the cost of settling time; buffer if loaded |

Results from simulation so far, using the 2-stage RC above with no load and no interpolator:
- Audio: 76 dB SINAD in the 300–3400 Hz band at −6 dBFS. Images at 7 and 9 kHz only 18–21 dB below the tone. PDM noise 31 dB down at 20–100 kHz, 53 dB down above 100 kHz.
- DC: mean output within about 0.4 mV of ideal, ripple about 1 mV rms (7 mV peak-to-peak), nothing measurable below 20 kHz.

### Filter ICs

**Switched-capacitor (clocked)**

| Part | Response | Corner range | Notes |
|---|---|---|---|
| MAX7404 / MAX7407 (3 V), MAX7400 / MAX7403 (5 V) | 8th-order elliptic low-pass | 1 Hz to 10 kHz, clock = 100 × corner | MAX7400/7404: 82 dB stopband, transition ratio 1.5. MAX7403/7407: 60 dB stopband, transition ratio 1.2. External clock input, so the FPGA can set the corner. |
| MAX293 / MAX294 | 8th-order elliptic low-pass | up to 25 kHz | Uncommitted op-amp on chip for anti-aliasing or clock-noise filtering |
| MAX7480 | 8th-order Butterworth low-pass | 1 Hz to 2 kHz | Corner too low for the 3.4 kHz voice band; not suitable |

A MAX7407 with its corner at 3.4 kHz (clock about 340 kHz from the FPGA) reaches its stopband at about 4.1 kHz, below the lowest 8 kHz image at 4.6 kHz, so images are about 60 dB down without an interpolator.

Caveats for switched-capacitor filters:
- They are sampled filters: the 5 MHz PDM noise must be removed before the input (the existing 2-stage RC does this), or it aliases into the audio band.
- Clock feedthrough at the output (about 340 kHz) needs a simple RC after the filter.
- Output offset of about ±5 mV and THD+N of −82 dB at best: suitable for audio, not for the DC output.

**Continuous-time active (no clock)**

| Part | Response | Corner range | Notes |
|---|---|---|---|
| LTC1563-2 / LTC1563-3 | 4th-order Butterworth / Bessel low-pass, active RC | 256 Hz to 256 kHz, one resistor value sets the corner | Rail-to-rail, low DC offset (16-bit systems), no clock artefacts; two in cascade give 8th order. Good for the DC output, or audio with the interpolator. Not steep enough alone to remove the 4.6 kHz image. |
| LTC1569-7 | 10th-order linear-phase low-pass | one resistor sets the corner | 57 dB at 1.5 × corner, 60 dB at 2 × corner: too gradual to remove the 4.6 kHz image fully without the interpolator. Internally sampled, so needs input filtering too. |

### Audio routes compared

| Route | FPGA work | Analogue | Effort (instead of work package C) | Notes |
|---|---|---|---|---|
| ×25 interpolator + simple filter | Interpolator (work package C) | 2-stage RC + buffer or headphone amplifier, optionally LTC1563 | 4–4.5 days | Cleanest result, no clock artefacts, stopband set by fixed coefficients |
| Switched-capacitor filter, no interpolator | Clock output for the filter (about 340 kHz), register for the corner | 2-stage RC, MAX7407, output RC, headphone amplifier | about 1.5–2 days | Faster to evaluate; adds one IC, clock feedthrough and offset to manage |

### DC output

Use the 2-stage RC with a buffer, or an LTC1563 where lower ripple or a sharper response is needed. Avoid switched-capacitor filters on the DC path because of their offset and clock ripple.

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
| MAX7404 / MAX7407 (candidate filter) | Production | Analog Devices (ex-Maxim); family introduced in 1998 |
| LTC1563 (candidate filter) | Production | Analog Devices (ex-Linear Technology) |

- **Current risk for the legacy parts is low to moderate:** neither is end-of-life, but TI already points new designs elsewhere. If either moves to NRND or obsolete, the successors need a board change and new drivers.
- **With the sigma-delta approach,** the DAC function depends only on the Artix-7, which the system already uses and which is supported through 2040, plus generic passives and op-amps available from several manufacturers.
- **The modulator is portable:** it is HLS/HDL, so it moves to a future FPGA with a re-synthesis instead of a hardware redesign.
- **Tool version lock:** the flow is built on Vivado and Vitis HLS 2023.1. Archive the generated RTL and packaged IP with each release, so a later tool version does not silently change the modulator.

Sources: [TI DAC5311](https://www.ti.com/product/DAC5311), [TI TLV320AIC3204](https://www.ti.com/product/TLV320AIC3204), [AMD lifecycle extension](https://www.amd.com/en/blogs/2024/amd-supports-new-long-lifecycle-fpga-designs-thro.html), [ADI MAX7404](https://www.analog.com/en/products/max7404.html), [ADI LTC1563](https://www.analog.com/en/products/ltc1563.html)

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













-------------------------------------------------------------------------------
--! @file sdm_dac_wb.vhd
--! @brief Sigma-delta DAC with Wishbone sample FIFO
--! @details Audio samples are written over Wishbone into a FIFO. A sample
--! tick at G_SAMPLE_FREQ_HZ pops one sample and holds it on the input of the
--! HLS 2nd-order CIFB modulator (sdm_cifb_2nd), which is clocked by a
--! sample_valid strobe at G_PDM_FREQ_HZ. The 1-bit PDM output is registered
--! in an IOB flop and drives the pin feeding the analogue reconstruction
--! filter.
--!
--! Register map (word addresses):
--!   0  REG_ID            ID_REV (read)
--!   1  REG_CTRL          bit 0 EN, bit 1 HOLD, bit 2 FLUSH (write 1, reads 0)
--!                        EN   = 0: no samples popped, modulator input is 0
--!                        HOLD = 1: on underrun hold the last sample
--!                        HOLD = 0: on underrun output 0
--!   2  REG_DATA          write: push one 13-bit signed sample (bits 12:0)
--!                        read : sample currently on the modulator input
--!   3  REG_LEVEL         FIFO occupancy (read)
--!   4  REG_STATUS        bit 0 empty, bit 1 full, bit 2 level < threshold,
--!                        bit 3 underrun count /= 0, bit 4 overrun count /= 0
--!   5  REG_THRESHOLD     IRQ_LEVEL_O asserts while EN and level < threshold
--!                        (read/write, reset value C_DEPTH / 2)
--!   6  REG_UNDERRUN_CNT  sample ticks with an empty FIFO (read, any write clears)
--!   7  REG_OVERRUN_CNT   samples dropped because the FIFO was full
--!                        (read, any write clears)
--!   8  REG_DEPTH         FIFO depth (read)
--!
--! Single-cycle-ack pattern as iq_dma_regs. Side effects (push, flush,
--! counter clears) fire once per access via wb_active, so a held strobe
--! does not push the same sample twice.
-------------------------------------------------------------------------------
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

use work.sdm_wb_pkg.all;

entity sdm_dac_wb is
  generic(
    --! CLK_I frequency in Hz
    G_CLK_FREQ_HZ    : positive              := 80_000_000;
    --! PDM (modulator update) rate in Hz, must divide G_CLK_FREQ_HZ
    G_PDM_FREQ_HZ    : positive              := 5_000_000;
    --! audio sample rate in Hz, must divide G_PDM_FREQ_HZ (OSR = PDM / sample)
    G_SAMPLE_FREQ_HZ : positive              := 8_000;
    --! log2 of the FIFO depth
    G_FIFO_ADR_BITS  : positive range 2 to 15 := 10;
    --! '1' for active low reset, '0' for active high
    INVERT_RESET     : std_logic             := '0'
  );
  port(
    --! Clock input
    CLK_I       : in  std_logic;
    --! Synchronous reset
    RST_I       : in  std_logic;

    --! Wishbone address block input
    WB_ADR_I    : in  std_logic_vector(WB_BLOCK_ADR_WIDTH - 1 downto 0);
    --! Wishbone write data bus input
    WB_DAT_I    : in  std_logic_vector(WB_DAT_WIDTH - 1 downto 0);
    --! Wishbone read data bus output
    WB_DAT_O    : out std_logic_vector(WB_DAT_WIDTH - 1 downto 0);
    --! Wishbone strobe signal input
    WB_STB_I    : in  std_logic;
    --! Wishbone cycle signal input
    WB_CYC_I    : in  std_logic;
    --! Wishbone write enable signal input
    WB_WE_I     : in  std_logic;
    --! Wishbone acknowledge signal output
    WB_ACK_O    : out std_logic;

    --! PDM bitstream to the reconstruction filter (IOB flop)
    PDM_O       : out std_logic;
    --! FIFO below threshold while enabled, for host refill
    IRQ_LEVEL_O : out std_logic
  );
end entity;

-------------------------------------------------------------------------------
--! @brief See entity declaration
-------------------------------------------------------------------------------
architecture behavioral of sdm_dac_wb is
  --! block ID, distinct from 0xDEAD and from the IDs of other blocks
  constant ID_REV            : std_logic_vector(WB_DAT_WIDTH - 1 downto 0) := x"5D01";
  --! register offsets
  constant REG_ID            : natural := 0;
  constant REG_CTRL          : natural := 1;
  constant REG_DATA          : natural := 2;
  constant REG_LEVEL         : natural := 3;
  constant REG_STATUS        : natural := 4;
  constant REG_THRESHOLD     : natural := 5;
  constant REG_UNDERRUN_CNT  : natural := 6;
  constant REG_OVERRUN_CNT   : natural := 7;
  constant REG_DEPTH         : natural := 8;

  --! control register bits
  constant CTRL_EN           : natural := 0;
  constant CTRL_HOLD         : natural := 1;
  constant CTRL_FLUSH        : natural := 2;
  constant CTRL_WIDTH        : natural := 2;   -- stored bits; FLUSH is a pulse

  --! status register bits
  constant STAT_EMPTY        : natural := 0;
  constant STAT_FULL         : natural := 1;
  constant STAT_BELOW_TH     : natural := 2;
  constant STAT_UNDERRUN     : natural := 3;
  constant STAT_OVERRUN      : natural := 4;

  --! sample width at the modulator input
  constant SAMPLE_WIDTH      : natural := 13;

  --! clock dividers
  constant C_PDM_DIV         : positive := G_CLK_FREQ_HZ / G_PDM_FREQ_HZ;
  constant C_OSR             : positive := G_PDM_FREQ_HZ / G_SAMPLE_FREQ_HZ;
  --! FIFO depth
  constant C_DEPTH           : positive := 2**G_FIFO_ADR_BITS;

  type ram_t is array (0 to C_DEPTH - 1) of std_logic_vector(SAMPLE_WIDTH - 1 downto 0);

  --! active-high reset
  signal rst         : std_logic;
  --! control register value
  signal ctrl_reg    : std_logic_vector(CTRL_WIDTH - 1 downto 0);
  --! FIFO level threshold
  signal threshold   : unsigned(15 downto 0);
  --! Wishbone transaction to this block is active (for single-cycle side effects)
  signal wb_active   : std_logic;
  --! single-cycle requests from the register interface
  signal push        : std_logic;
  signal push_data   : std_logic_vector(SAMPLE_WIDTH - 1 downto 0);
  signal flush       : std_logic;
  signal clr_unr     : std_logic;
  signal clr_ovr     : std_logic;

  --! rate ticks
  signal div_cnt     : natural range 0 to C_PDM_DIV - 1;
  signal osr_cnt     : natural range 0 to C_OSR - 1;
  signal pdm_tick    : std_logic;
  signal sample_tick : std_logic;

  --! FIFO
  signal ram         : ram_t;
  signal ram_q       : std_logic_vector(SAMPLE_WIDTH - 1 downto 0);
  signal ram_we      : std_logic;
  signal wr_ptr      : unsigned(G_FIFO_ADR_BITS downto 0);
  signal rd_ptr      : unsigned(G_FIFO_ADR_BITS downto 0);
  signal level       : unsigned(G_FIFO_ADR_BITS downto 0);
  signal fifo_empty  : std_logic;
  signal fifo_full   : std_logic;
  signal below_th    : std_logic;
  signal unr_flag    : std_logic;
  signal ovr_flag    : std_logic;
  signal pop_d       : std_logic;
  signal unr_cnt     : unsigned(15 downto 0);
  signal ovr_cnt     : unsigned(15 downto 0);

  --! modulator input and output
  signal sample      : signed(SAMPLE_WIDTH - 1 downto 0);
  signal sample_slv  : std_logic_vector(SAMPLE_WIDTH - 1 downto 0);
  signal pdm_bit     : std_logic_vector(0 downto 0);
  signal pdm_q       : std_logic := '0';

  attribute IOB : string;
  attribute IOB of pdm_q : signal is "TRUE";

  --! HLS modulator, instance sdm_cifb_2nd_0 of the IP exported by run_hls.tcl
  --! (xilinx.com:hls:sdm_cifb_2nd:1.0), created in prj.tcl. Ports as in the
  --! IP instantiation template (sdm_cifb_2nd_0.vho); check if they differ.
  component sdm_cifb_2nd_0 is
    port(
      ap_clk       : in  std_logic;
      ap_rst       : in  std_logic;
      u            : in  std_logic_vector(12 downto 0);
      sample_valid : in  std_logic_vector(0 downto 0);
      ap_return    : out std_logic_vector(0 downto 0)
    );
  end component;

begin

  assert G_CLK_FREQ_HZ mod G_PDM_FREQ_HZ = 0
    report "sdm_dac_wb: G_PDM_FREQ_HZ must divide G_CLK_FREQ_HZ" severity failure;
  assert G_PDM_FREQ_HZ mod G_SAMPLE_FREQ_HZ = 0
    report "sdm_dac_wb: G_SAMPLE_FREQ_HZ must divide G_PDM_FREQ_HZ" severity failure;

  rst <= RST_I xor INVERT_RESET;

  level      <= wr_ptr - rd_ptr;
  fifo_empty <= '1' when level = 0       else '0';
  fifo_full  <= '1' when level = C_DEPTH else '0';
  below_th   <= ctrl_reg(CTRL_EN) when resize(level, 16) < threshold else '0';
  unr_flag   <= '0' when unr_cnt = 0 else '1';
  ovr_flag   <= '0' when ovr_cnt = 0 else '1';
  ram_we     <= push and not fifo_full and not rst and not flush;
  sample_slv <= std_logic_vector(sample);
  PDM_O      <= pdm_q;

  -----------------------------------------------------------------------------
  --! @brief PDM and sample rate ticks
  -----------------------------------------------------------------------------
  rate_ticks : process(CLK_I)
  begin
    if rising_edge(CLK_I) then
      pdm_tick    <= '0';
      sample_tick <= '0';
      if (rst = '1') then
        div_cnt <= 0;
        osr_cnt <= 0;
      elsif (div_cnt = C_PDM_DIV - 1) then
        div_cnt  <= 0;
        pdm_tick <= '1';
        if (osr_cnt = C_OSR - 1) then
          osr_cnt     <= 0;
          sample_tick <= '1';
        else
          osr_cnt <= osr_cnt + 1;
        end if;
      else
        div_cnt <= div_cnt + 1;
      end if;
    end if;
  end process;

  -----------------------------------------------------------------------------
  --! @brief FIFO storage (simple dual port, registered read)
  -----------------------------------------------------------------------------
  fifo_ram : process(CLK_I)
  begin
    if rising_edge(CLK_I) then
      if (ram_we = '1') then
        ram(to_integer(wr_ptr(G_FIFO_ADR_BITS - 1 downto 0))) <= push_data;
      end if;
      ram_q <= ram(to_integer(rd_ptr(G_FIFO_ADR_BITS - 1 downto 0)));
    end if;
  end process;

  -----------------------------------------------------------------------------
  --! @brief FIFO pointers, sample pop, underrun / overrun counters
  -----------------------------------------------------------------------------
  fifo_ctrl : process(CLK_I)
  begin
    if rising_edge(CLK_I) then
      pop_d <= '0';

      if (rst = '1') then
        wr_ptr  <= (others => '0');
        rd_ptr  <= (others => '0');
        sample  <= (others => '0');
        unr_cnt <= (others => '0');
        ovr_cnt <= (others => '0');
      else
        if (flush = '1') then
          wr_ptr <= (others => '0');
          rd_ptr <= (others => '0');
        else
          -- push from the register interface
          if (push = '1') then
            if (fifo_full = '1') then
              if (ovr_cnt /= x"FFFF") then
                ovr_cnt <= ovr_cnt + 1;
              end if;
            else
              wr_ptr <= wr_ptr + 1;
            end if;
          end if;

          -- pop one sample per sample tick
          if (sample_tick = '1' and ctrl_reg(CTRL_EN) = '1') then
            if (fifo_empty = '0') then
              rd_ptr <= rd_ptr + 1;     -- ram_q holds the popped word next cycle
              pop_d  <= '1';
            else
              if (unr_cnt /= x"FFFF") then
                unr_cnt <= unr_cnt + 1;
              end if;
              if (ctrl_reg(CTRL_HOLD) = '0') then
                sample <= (others => '0');
              end if;
            end if;
          end if;
        end if;

        if (pop_d = '1') then
          sample <= signed(ram_q);
        end if;

        if (ctrl_reg(CTRL_EN) = '0') then
          sample <= (others => '0');
        end if;

        if (clr_unr = '1') then
          unr_cnt <= (others => '0');
        end if;
        if (clr_ovr = '1') then
          ovr_cnt <= (others => '0');
        end if;
      end if;
    end if;
  end process;

  -----------------------------------------------------------------------------
  --! @brief HLS 2nd-order CIFB sigma-delta modulator
  -----------------------------------------------------------------------------
  sdm : sdm_cifb_2nd_0
    port map(
      ap_clk          => CLK_I,
      ap_rst          => rst,
      u               => sample_slv,
      sample_valid(0) => pdm_tick,
      ap_return       => pdm_bit
    );

  -----------------------------------------------------------------------------
  --! @brief Output flop (packed into the IOB) and refill request
  -----------------------------------------------------------------------------
  outputs : process(CLK_I)
  begin
    if rising_edge(CLK_I) then
      pdm_q       <= pdm_bit(0);
      IRQ_LEVEL_O <= below_th;
    end if;
  end process;

  -----------------------------------------------------------------------------
  --! @brief Wishbone register interface
  -----------------------------------------------------------------------------
  wb_registers : process(CLK_I)
  begin
    if rising_edge(CLK_I) then
      -- clear outputs so that they only remain active for minimum time
      WB_ACK_O  <= '0';
      WB_DAT_O  <= (others => '0');
      wb_active <= '0';
      push      <= '0';
      flush     <= '0';
      clr_unr   <= '0';
      clr_ovr   <= '0';

      if (RST_I = not (INVERT_RESET)) then
        ctrl_reg  <= (others => '0');
        threshold <= to_unsigned(C_DEPTH / 2, 16);
        push_data <= (others => '0');
      elsif ((WB_CYC_I and WB_STB_I) = '1') then
        WB_ACK_O  <= '1';
        wb_active <= '1';

        if (WB_WE_I = '1') then -- write transaction
          case to_integer(unsigned(WB_ADR_I)) is
            when REG_CTRL         => ctrl_reg  <= WB_DAT_I(CTRL_WIDTH - 1 downto 0);
                                     flush     <= WB_DAT_I(CTRL_FLUSH) and not (wb_active); -- one pulse
            when REG_DATA         => push_data <= WB_DAT_I(SAMPLE_WIDTH - 1 downto 0);
                                     push      <= not (wb_active);                          -- one pulse
            when REG_THRESHOLD    => threshold <= resize(unsigned(WB_DAT_I), 16);
            when REG_UNDERRUN_CNT => clr_unr   <= not (wb_active);                          -- one pulse
            when REG_OVERRUN_CNT  => clr_ovr   <= not (wb_active);                          -- one pulse
            when others           => null;
          end case;
        else -- read transaction
          case to_integer(unsigned(WB_ADR_I)) is
            when REG_ID           => WB_DAT_O <= ID_REV;
            when REG_CTRL         => WB_DAT_O <= std_logic_vector(resize(unsigned(ctrl_reg), WB_DAT_WIDTH));
            when REG_DATA         => WB_DAT_O <= std_logic_vector(resize(sample, WB_DAT_WIDTH));
            when REG_LEVEL        => WB_DAT_O <= std_logic_vector(resize(level, WB_DAT_WIDTH));
            when REG_STATUS       => WB_DAT_O <= (STAT_EMPTY    => fifo_empty,
                                                  STAT_FULL     => fifo_full,
                                                  STAT_BELOW_TH => below_th,
                                                  STAT_UNDERRUN => unr_flag,
                                                  STAT_OVERRUN  => ovr_flag,
                                                  others        => '0');
            when REG_THRESHOLD    => WB_DAT_O <= std_logic_vector(resize(threshold, WB_DAT_WIDTH));
            when REG_UNDERRUN_CNT => WB_DAT_O <= std_logic_vector(resize(unr_cnt, WB_DAT_WIDTH));
            when REG_OVERRUN_CNT  => WB_DAT_O <= std_logic_vector(resize(ovr_cnt, WB_DAT_WIDTH));
            when REG_DEPTH        => WB_DAT_O <= std_logic_vector(to_unsigned(C_DEPTH, WB_DAT_WIDTH));
            when others           => null; -- acked, reads 0x0000
          end case;
        end if;
      end if;
    end if;
  end process;

end architecture;









-------------------------------------------------------------------------------
--! @file sdm_wb_pkg.vhd
--! @brief Wishbone bus widths for sdm_dac_wb
--! @details Stand-in for the project-wide Wishbone package. If your design
--! already defines WB_BLOCK_ADR_WIDTH and WB_DAT_WIDTH, delete this file and
--! change the "use work.sdm_wb_pkg.all" line in sdm_dac_wb.vhd.
-------------------------------------------------------------------------------
library ieee;
use ieee.std_logic_1164.all;

package sdm_wb_pkg is
  --! Wishbone block address width (word address inside the block)
  constant WB_BLOCK_ADR_WIDTH : natural := 4;
  --! Wishbone data width
  constant WB_DAT_WIDTH       : natural := 16;
end package;


















//-----------------------------------------------------------------------------
// tb_sdm_dac_wb.sv
//
// Self-checking testbench for sdm_dac_wb (VHDL + Vitis HLS RTL) in Vivado
// 2023.1 xsim. Acts as the Wishbone host:
//   1. ID, DEPTH and THRESHOLD reset values
//   2. Overrun: DEPTH + 3 writes with EN = 0 -> LEVEL = DEPTH, OVERRUN_CNT = 3
//      (also proves one push per Wishbone access); counter clear; FLUSH
//   3. Streaming: 1 kHz sine at -6 dBFS, 8 kHz sample rate (as sinad.py),
//      prefilled, then refilled whenever IRQ_LEVEL_O asserts.
//      The PDM output is reconstructed by averaging it over each sample
//      period; amplitude, tone frequency and SNR of the reconstruction are
//      checked over 128 samples (16 tone periods, coherent).
//   4. Underrun: refills stop; UNDERRUN_CNT counts, HOLD keeps the last
//      sample, HOLD = 0 drops to 0; counter clear; disable.
//
// Analogue model: the PDM pin (0 / V_HIGH) drives an unloaded two-stage RC
// ladder (R1-C1, R2-C2, values below match the LTspice schematic), solved
// every clock. Over a 16 ms window during streaming its output is checked
// for DC level and 1 kHz amplitude, and written to vout_data.txt.
//
// Outputs:
//   pdm_output.pwl  PDM pin as an LTspice PWL source (0 / 3.3 V, 1 ns edges),
//                   same format as sdm_cifb_2nd_tb.cpp, for the analogue
//                   filter in LTspice and sinad.py
//   sdm_recon.csv   per-sample reconstruction: k, time_us, recon (-1..+1)
//   vout_data.txt   RC filter output, time and voltage at 1 MHz, in the
//                   format read by sinad.py (python3 sinad.py)
//-----------------------------------------------------------------------------
`timescale 1ns / 1ps

module tb_sdm_dac_wb;

    localparam int  CLK_FREQ_HZ     = 80_000_000;
    localparam int  PDM_FREQ_HZ     = 5_000_000;
    localparam int  SAMPLE_FREQ_HZ  = 8_000;
    localparam int  FIFO_ADR_BITS   = 6;            // 64 samples keeps the run short
    localparam int  DEPTH           = 2 ** FIFO_ADR_BITS;

    localparam real CLK_PERIOD      = 1.0e9 / CLK_FREQ_HZ;
    localparam int  CLKS_PER_SAMPLE = CLK_FREQ_HZ / SAMPLE_FREQ_HZ;

    // Test tone
    localparam real F_SIG           = 1000.0;
    localparam real AMP             = 2048.0;       // -6 dBFS of 4096
    localparam int  N_SKIP          = 8;            // reconstruction samples to skip
    localparam int  N_ANALYSE       = 128;          // 16 periods of 1 kHz at 8 kHz
    localparam int  K_SIG           = 16;           // DFT bin of the tone
    localparam int  N_STREAM        = 200;          // samples written in total

    // Pass limits
    localparam real AMP_EXP         = AMP / 4096.0;
    localparam real AMP_TOL         = 0.06;         // window alignment costs up to ~8 %
    localparam real SNR_MIN_DB      = 40.0;

    localparam real V_HIGH          = 3.3;
    localparam real T_EDGE_NS       = 1.0;

    // Reconstruction filter (LTspice: R1 1k, C1 10n, R7 1k, C6 3.3n, no load)
    localparam real R1              = 1.0e3;
    localparam real C1              = 10.0e-9;
    localparam real R2              = 1.0e3;
    localparam real C2              = 3.3e-9;
    localparam int  VOUT_DIV        = 80;           // 80 MHz / 80 = 1 MHz output rate
    localparam real T_VOUT_START    = 1.0e6;        // ns after enable
    localparam real T_VOUT_LEN      = 16.0e6;       // ns, 16 periods of 1 kHz
    localparam real VOUT_AMP_TOL    = 0.03;

    localparam int    ADR_W         = 4;            // WB_BLOCK_ADR_WIDTH
    localparam int    DAT_W         = 16;           // WB_DAT_WIDTH
    localparam logic [DAT_W-1:0] ID_REV = 16'h5D01;

    // Register word addresses
    localparam logic [ADR_W-1:0] REG_ID           = 4'd0;
    localparam logic [ADR_W-1:0] REG_CTRL         = 4'd1;
    localparam logic [ADR_W-1:0] REG_DATA         = 4'd2;
    localparam logic [ADR_W-1:0] REG_LEVEL        = 4'd3;
    localparam logic [ADR_W-1:0] REG_STATUS       = 4'd4;
    localparam logic [ADR_W-1:0] REG_THRESHOLD    = 4'd5;
    localparam logic [ADR_W-1:0] REG_UNDERRUN_CNT = 4'd6;
    localparam logic [ADR_W-1:0] REG_OVERRUN_CNT  = 4'd7;
    localparam logic [ADR_W-1:0] REG_DEPTH        = 4'd8;

    localparam logic [DAT_W-1:0] CTRL_EN    = 16'h0001;
    localparam logic [DAT_W-1:0] CTRL_HOLD  = 16'h0002;
    localparam logic [DAT_W-1:0] CTRL_FLUSH = 16'h0004;

    localparam int ST_EMPTY = 0, ST_FULL = 1, ST_BELOW_TH = 2, ST_UNDERRUN = 3, ST_OVERRUN = 4;

    logic             clk = 1'b0;
    logic             rst = 1'b1;

    logic [ADR_W-1:0] wb_adr   = '0;
    logic [DAT_W-1:0] wb_dat_w = '0;
    logic [DAT_W-1:0] wb_dat_r;
    logic             wb_stb   = 1'b0;
    logic             wb_cyc   = 1'b0;
    logic             wb_we    = 1'b0;
    logic             wb_ack;

    logic             pdm;
    logic             irq_level;

    int errors = 0;

    always #(CLK_PERIOD / 2.0) clk = ~clk;

    //-------------------------------------------------------------------------
    // DUT
    //-------------------------------------------------------------------------
    sdm_dac_wb #(
        .G_CLK_FREQ_HZ    (CLK_FREQ_HZ),
        .G_PDM_FREQ_HZ    (PDM_FREQ_HZ),
        .G_SAMPLE_FREQ_HZ (SAMPLE_FREQ_HZ),
        .G_FIFO_ADR_BITS  (FIFO_ADR_BITS)
    ) dut (
        .CLK_I       (clk),
        .RST_I       (rst),
        .WB_ADR_I    (wb_adr),
        .WB_DAT_I    (wb_dat_w),
        .WB_DAT_O    (wb_dat_r),
        .WB_STB_I    (wb_stb),
        .WB_CYC_I    (wb_cyc),
        .WB_WE_I     (wb_we),
        .WB_ACK_O    (wb_ack),
        .PDM_O       (pdm),
        .IRQ_LEVEL_O (irq_level)
    );

    //-------------------------------------------------------------------------
    // Wishbone (classic) master tasks. The slave acks one cycle after
    // CYC & STB; CYC/STB drop on the cycle ACK is seen, then one idle cycle.
    //-------------------------------------------------------------------------
    task automatic wb_read(input logic [ADR_W-1:0] adr, output logic [DAT_W-1:0] data);
        int timeout = 0;
        @(posedge clk);
        wb_adr <= adr;
        wb_we  <= 1'b0;
        wb_cyc <= 1'b1;
        wb_stb <= 1'b1;
        do begin
            @(posedge clk);
            timeout++;
        end while (!wb_ack && timeout < 16);
        if (!wb_ack) begin
            $error("WB read 0x%0h: no ACK", adr);
            errors++;
        end
        data = wb_dat_r;
        wb_cyc <= 1'b0;
        wb_stb <= 1'b0;
        @(posedge clk);
    endtask

    task automatic wb_write(input logic [ADR_W-1:0] adr, input logic [DAT_W-1:0] data);
        int timeout = 0;
        @(posedge clk);
        wb_adr   <= adr;
        wb_dat_w <= data;
        wb_we    <= 1'b1;
        wb_cyc   <= 1'b1;
        wb_stb   <= 1'b1;
        do begin
            @(posedge clk);
            timeout++;
        end while (!wb_ack && timeout < 16);
        if (!wb_ack) begin
            $error("WB write 0x%0h: no ACK", adr);
            errors++;
        end
        wb_cyc <= 1'b0;
        wb_stb <= 1'b0;
        wb_we  <= 1'b0;
        @(posedge clk);
    endtask

    task automatic expect_reg(input string name, input logic [ADR_W-1:0] adr, input logic [DAT_W-1:0] exp);
        logic [DAT_W-1:0] d;
        wb_read(adr, d);
        if (d !== exp) begin
            $error("%-14s = 0x%04h, expected 0x%04h", name, d, exp);
            errors++;
        end else begin
            $display("  PASS %-14s = 0x%04h", name, d);
        end
    endtask

    task automatic expect_bit(input string name, input int bitn, input logic exp);
        logic [DAT_W-1:0] d;
        wb_read(REG_STATUS, d);
        if (d[bitn] !== exp) begin
            $error("STATUS.%-9s = %b, expected %b (STATUS 0x%04h)", name, d[bitn], exp, d);
            errors++;
        end else begin
            $display("  PASS STATUS.%-9s = %b", name, d[bitn]);
        end
    endtask

    //-------------------------------------------------------------------------
    // Test tone (13-bit signed, sign-extended to 16 bits)
    //-------------------------------------------------------------------------
    int sample_idx = 0;
    logic [DAT_W-1:0] last_written;

    function automatic logic [DAT_W-1:0] tone(int n);
        real v;
        int  s;
        v = AMP * $sin(2.0 * 3.14159265358979 * F_SIG * n / SAMPLE_FREQ_HZ);
        s = (v >= 0.0) ? int'(v + 0.5) : -int'(-v + 0.5);
        if (s >  4095) s =  4095;
        if (s < -4096) s = -4096;
        return DAT_W'(s);
    endfunction

    task automatic push_tone();
        last_written = tone(sample_idx);
        wb_write(REG_DATA, last_written);
        sample_idx++;
    endtask

    //-------------------------------------------------------------------------
    // PWL writer: two points per PDM transition (1 ns edge)
    //-------------------------------------------------------------------------
    int   pwl;
    logic pdm_prev = 1'b0;

    initial begin
        pwl = $fopen("pdm_output.pwl", "w");
        $fdisplay(pwl, "0.0 0.0");
    end

    always @(pdm) begin
        if (pdm !== pdm_prev && (pdm === 1'b0 || pdm === 1'b1)) begin
            real t;
            t = $realtime * 1.0e-9;
            $fdisplay(pwl, "%.9e %.1f", t - T_EDGE_NS * 1.0e-9, pdm_prev ? V_HIGH : 0.0);
            $fdisplay(pwl, "%.9e %.1f", t, pdm ? V_HIGH : 0.0);
            pdm_prev = pdm;
        end
    end

    //-------------------------------------------------------------------------
    // Reconstruction: average of the PDM bit over each sample period
    // (y = 2 * ones / CLKS_PER_SAMPLE - 1, range -1..+1)
    //-------------------------------------------------------------------------
    bit   recon_on = 0;
    int   recon_clk = 0;
    int   recon_ones = 0;
    real  recon [$];
    int   csv;

    initial begin
        csv = $fopen("sdm_recon.csv", "w");
        $fdisplay(csv, "k,time_us,recon");
    end

    always @(posedge clk) begin
        if (recon_on) begin
            if (pdm === 1'b1) recon_ones++;
            recon_clk++;
            if (recon_clk == CLKS_PER_SAMPLE) begin
                real y;
                y = 2.0 * recon_ones / CLKS_PER_SAMPLE - 1.0;
                $fdisplay(csv, "%0d,%.3f,%.6f", recon.size(), $realtime / 1000.0, y);
                recon.push_back(y);
                recon_clk  = 0;
                recon_ones = 0;
            end
        end
    end

    //-------------------------------------------------------------------------
    // Analogue reconstruction filter: V(pin) -R1- v1 (C1) -R2- v2 (C2)
    // Forward Euler at the clock period (12.5 ns, well below the smallest
    // time constant R2*C2 = 3.3 us).
    //-------------------------------------------------------------------------
    real v1 = 0.0;
    real v2 = 0.0;
    bit  vout_on = 0;
    int  vout_div = 0;
    real vout [$];
    int  vout_fd;

    initial begin
        vout_fd = $fopen("vout_data.txt", "w");
        $fdisplay(vout_fd, "time\tV(out)");
    end

    always @(posedge clk) begin
        real dt, vin, i1, i2;
        dt  = CLK_PERIOD * 1.0e-9;
        vin = (pdm === 1'b1) ? V_HIGH : 0.0;
        i1  = (vin - v1) / R1;
        i2  = (v1 - v2) / R2;
        v1  = v1 + dt * (i1 - i2) / C1;
        v2  = v2 + dt * i2 / C2;
        if (vout_on) begin
            if (vout_div == 0) begin
                $fdisplay(vout_fd, "%.9e\t%.6f", $realtime * 1.0e-9, v2);
                vout.push_back(v2);
            end
            vout_div = (vout_div == VOUT_DIV - 1) ? 0 : vout_div + 1;
        end
    end

    // Expected tone at the filter output: amplitude x zero-order-hold droop x |H(f)|
    function automatic real vout_amp_expected();
        real pi = 3.14159265358979;
        real w, a1, a2, x, zoh, h;
        w   = 2.0 * pi * F_SIG;
        a1  = R1 * C1 + R2 * C2 + R1 * C2;
        a2  = R1 * R2 * C1 * C2;
        h   = 1.0 / $sqrt((1.0 - a2 * w * w) ** 2 + (a1 * w) ** 2);
        x   = pi * F_SIG / SAMPLE_FREQ_HZ;
        zoh = $sin(x) / x;
        return (AMP / 4096.0) * (V_HIGH / 2.0) * zoh * h;
    endfunction

    task automatic analyse_vout();
        real pi2 = 2.0 * 3.14159265358979;
        real fs  = real'(CLK_FREQ_HZ) / VOUT_DIV;
        real mean = 0.0, re = 0.0, im = 0.0, amp, ph, rms = 0.0, exp_amp;
        int  n = vout.size();

        if (n < 1000) begin
            $error("only %0d filter output samples", n);
            errors++;
            return;
        end
        foreach (vout[k]) mean += vout[k];
        mean /= n;
        foreach (vout[k]) begin
            re += (vout[k] - mean) * $cos(pi2 * F_SIG * k / fs);
            im -= (vout[k] - mean) * $sin(pi2 * F_SIG * k / fs);
        end
        amp = 2.0 * $sqrt(re * re + im * im) / n;
        ph  = $atan2(im, re);
        foreach (vout[k]) begin
            real e;
            e = vout[k] - mean - amp * $cos(pi2 * F_SIG * k / fs + ph);
            rms += e * e;
        end
        rms     = $sqrt(rms / n);
        exp_amp = vout_amp_expected();

        if (mean < 0.99 * V_HIGH / 2.0 || mean > 1.01 * V_HIGH / 2.0) begin
            $error("filter output DC %.4f V, expected %.4f V", mean, V_HIGH / 2.0);
            errors++;
        end else begin
            $display("  PASS filter output DC %.4f V", mean);
        end
        if (amp < exp_amp * (1.0 - VOUT_AMP_TOL) || amp > exp_amp * (1.0 + VOUT_AMP_TOL)) begin
            $error("filter output 1 kHz amplitude %.4f V, expected %.4f V", amp, exp_amp);
            errors++;
        end else begin
            $display("  PASS filter output 1 kHz amplitude %.4f V peak (expected %.4f V)", amp, exp_amp);
        end
        $display("  INFO filter output residual (everything except DC and 1 kHz): %.2f mV rms, %.1f dB below the tone",
                 rms * 1.0e3, 20.0 * $log10((amp / $sqrt(2.0)) / rms));
        $display("  INFO run 'python3 sinad.py' on vout_data.txt for in-band SINAD / ENOB");
    endtask

    //-------------------------------------------------------------------------
    // Spectral checks on the reconstruction
    //-------------------------------------------------------------------------
    task automatic analyse();
        real pi2 = 2.0 * 3.14159265358979;
        real mean = 0.0, re, im, amp, ph, rms = 0.0, snr_db, mag, best_mag = 0.0;
        int  best_k = 0;

        if (recon.size() < N_SKIP + N_ANALYSE) begin
            $error("only %0d reconstruction samples, need %0d", recon.size(), N_SKIP + N_ANALYSE);
            errors++;
            return;
        end

        for (int n = 0; n < N_ANALYSE; n++) mean += recon[N_SKIP + n];
        mean /= N_ANALYSE;

        // Strongest bin must be the tone
        for (int k = 1; k < N_ANALYSE / 2; k++) begin
            re = 0.0; im = 0.0;
            for (int n = 0; n < N_ANALYSE; n++) begin
                re += (recon[N_SKIP + n] - mean) * $cos(pi2 * k * n / N_ANALYSE);
                im -= (recon[N_SKIP + n] - mean) * $sin(pi2 * k * n / N_ANALYSE);
            end
            mag = $sqrt(re * re + im * im);
            if (mag > best_mag) begin
                best_mag = mag;
                best_k   = k;
            end
        end
        if (best_k != K_SIG) begin
            $error("peak at bin %0d (%.0f Hz), expected bin %0d (%.0f Hz)",
                   best_k, best_k * real'(SAMPLE_FREQ_HZ) / N_ANALYSE, K_SIG, F_SIG);
            errors++;
        end else begin
            $display("  PASS tone at %.0f Hz", best_k * real'(SAMPLE_FREQ_HZ) / N_ANALYSE);
        end

        // Amplitude and phase of the tone, then residual
        re = 0.0; im = 0.0;
        for (int n = 0; n < N_ANALYSE; n++) begin
            re += (recon[N_SKIP + n] - mean) * $cos(pi2 * K_SIG * n / N_ANALYSE);
            im -= (recon[N_SKIP + n] - mean) * $sin(pi2 * K_SIG * n / N_ANALYSE);
        end
        amp = 2.0 * $sqrt(re * re + im * im) / N_ANALYSE;
        ph  = $atan2(im, re);
        for (int n = 0; n < N_ANALYSE; n++) begin
            real e;
            e = recon[N_SKIP + n] - mean - amp * $cos(pi2 * K_SIG * n / N_ANALYSE + ph);
            rms += e * e;
        end
        rms    = $sqrt(rms / N_ANALYSE);
        snr_db = 20.0 * $log10((amp / $sqrt(2.0)) / rms);

        if (amp < AMP_EXP * (1.0 - 2.0 * AMP_TOL) || amp > AMP_EXP * (1.0 + AMP_TOL)) begin
            $error("tone amplitude %.4f, expected about %.4f", amp, AMP_EXP);
            errors++;
        end else begin
            $display("  PASS tone amplitude %.4f of full scale (written %.4f)", amp, AMP_EXP);
        end
        if (mean < -0.01 || mean > 0.01) begin
            $error("DC offset %.4f", mean);
            errors++;
        end else begin
            $display("  PASS DC offset %.5f", mean);
        end
        if (snr_db < SNR_MIN_DB) begin
            $error("SNR %.1f dB, minimum %.1f dB", snr_db, SNR_MIN_DB);
            errors++;
        end else begin
            $display("  PASS SNR %.1f dB (boxcar reconstruction, limit %.1f dB)", snr_db, SNR_MIN_DB);
        end
    endtask

    //-------------------------------------------------------------------------
    // Stimulus
    //-------------------------------------------------------------------------
    initial begin
        logic [DAT_W-1:0] d;

        $timeformat(-3, 3, " ms", 0);
        repeat (20) @(posedge clk);
        rst <= 1'b0;
        repeat (5) @(posedge clk);

        $display("[%0t] Reset values", $time);
        expect_reg("ID",        REG_ID,        ID_REV);
        expect_reg("DEPTH",     REG_DEPTH,     DAT_W'(DEPTH));
        expect_reg("THRESHOLD", REG_THRESHOLD, DAT_W'(DEPTH / 2));
        expect_reg("LEVEL",     REG_LEVEL,     '0);
        expect_bit("EMPTY",     ST_EMPTY,      1'b1);
        expect_reg("unmapped",  4'hF,          '0);

        $display("[%0t] Overrun and flush (EN = 0)", $time);
        for (int i = 0; i < DEPTH + 3; i++) wb_write(REG_DATA, '0);
        expect_reg("LEVEL",        REG_LEVEL,       DAT_W'(DEPTH));
        expect_reg("OVERRUN_CNT",  REG_OVERRUN_CNT, 16'd3);
        expect_bit("FULL",         ST_FULL,         1'b1);
        expect_bit("OVERRUN",      ST_OVERRUN,      1'b1);
        if (irq_level !== 1'b0) begin
            $error("IRQ_LEVEL_O high while disabled");
            errors++;
        end
        wb_write(REG_OVERRUN_CNT, '0);
        expect_reg("OVERRUN_CNT",  REG_OVERRUN_CNT, '0);
        wb_write(REG_CTRL, CTRL_FLUSH);
        expect_reg("LEVEL",        REG_LEVEL,       '0);
        expect_bit("EMPTY",        ST_EMPTY,        1'b1);

        $display("[%0t] Streaming 1 kHz at -6 dBFS", $time);
        for (int i = 0; i < DEPTH; i++) push_tone();
        expect_reg("LEVEL",        REG_LEVEL,       DAT_W'(DEPTH));
        wb_write(REG_CTRL, CTRL_EN | CTRL_HOLD);
        recon_on = 1;
        fork
            begin
                #(T_VOUT_START);
                vout_on = 1;
                #(T_VOUT_LEN);
                vout_on = 0;
            end
        join_none

        while (sample_idx < N_STREAM) begin
            @(posedge clk iff irq_level);
            wb_read(REG_LEVEL, d);
            for (int i = d; i < DEPTH && sample_idx < N_STREAM; i++) push_tone();
        end
        expect_reg("UNDERRUN_CNT", REG_UNDERRUN_CNT, '0);
        expect_reg("OVERRUN_CNT",  REG_OVERRUN_CNT,  '0);

        $display("[%0t] Underrun (refills stopped)", $time);
        do begin
            #100us;
            wb_read(REG_LEVEL, d);
        end while (d != 0);
        recon_on = 0;
        #(5 * CLKS_PER_SAMPLE * CLK_PERIOD);
        wb_read(REG_UNDERRUN_CNT, d);
        if (d < 3) begin
            $error("UNDERRUN_CNT = %0d, expected at least 3", d);
            errors++;
        end else begin
            $display("  PASS UNDERRUN_CNT = %0d", d);
        end
        expect_bit("UNDERRUN",     ST_UNDERRUN, 1'b1);
        expect_reg("DATA (hold)",  REG_DATA,    last_written);

        wb_write(REG_CTRL, CTRL_EN);    // HOLD = 0: underrun outputs 0
        #(2 * CLKS_PER_SAMPLE * CLK_PERIOD);
        expect_reg("DATA (zero)",  REG_DATA,    '0);

        wb_write(REG_UNDERRUN_CNT, '0);
        expect_reg("UNDERRUN_CNT", REG_UNDERRUN_CNT, '0);
        expect_bit("UNDERRUN",     ST_UNDERRUN,      1'b0);

        wb_write(REG_CTRL, '0);
        repeat (4) @(posedge clk);
        if (irq_level !== 1'b0) begin
            $error("IRQ_LEVEL_O high after disable");
            errors++;
        end else begin
            $display("  PASS IRQ_LEVEL_O low after disable");
        end

        $display("[%0t] Reconstruction (%0d samples)", $time, recon.size());
        analyse();
        $display("[%0t] Filter output (%0d samples at 1 MHz)", $time, vout.size());
        analyse_vout();

        $fclose(pwl);
        $fclose(csv);
        $fclose(vout_fd);
        if (errors == 0) $display("*** TEST PASSED ***");
        else             $display("*** TEST FAILED: %0d error(s) ***", errors);
        $finish;
    end

    initial begin
        #60ms;
        $fatal(1, "Timeout");
    end

endmodule










## Sigma-delta DAC output on the ALINX AX7103
## Port names match sdm_dac_wb. If the core sits in a block design,
## rename to the external port names Vivado gives the wrapper.

## PDM output to the analogue reconstruction filter.
## Pick an expansion-header pin and uncomment; a pin on a quiet bank
## (no fast toggling neighbours) keeps supply noise off the audio.
#set_property PACKAGE_PIN <pin> [get_ports PDM_O]
set_property IOSTANDARD LVCMOS33 [get_ports PDM_O]
set_property SLEW FAST [get_ports PDM_O]
set_property DRIVE 8 [get_ports PDM_O]







#!/bin/bash

# add vivado and vitis hls to path
alias source="."
if ! command -v vivado &> /dev/null
then
  vivado=$(find /opt/ -wholename "/opt/Xilinx*/Vivado/2023.1/settings64.sh")
  . $vivado
fi
if ! command -v vitis_hls &> /dev/null
then
  vitis_hls=$(find /opt/ -wholename "/opt/Xilinx*/Vitis_HLS/2023.1/settings64.sh")
  . $vitis_hls
fi

# build and package the hls sigma-delta modulator in its own folder
(cd ../cifb_sigma_delta && ./run.sh --clean) || exit 1

rm -r ./project_1
vivado -mode batch -source ./prj.tcl









#create the project
create_project project_1 ./project_1 -part xc7a100tfgg484-2
set_property target_language VHDL [current_project]
#set up the ip-repo folder location
#(searched recursively, so it includes ../cifb_sigma_delta/sdm_hls_project/solution1/impl/ip)
set_property ip_repo_paths ../ [current_project]
update_ip_catalog
#instantiate the hls sigma-delta modulator ip core from the ip catalogue
create_ip -name sdm_cifb_2nd -vendor xilinx.com -library hls -version 1.0 -module_name sdm_cifb_2nd_0
generate_target {instantiation_template simulation synthesis} [get_ips sdm_cifb_2nd_0]
#add source files
add_files -norecurse {./sdm_wb_pkg.vhd ./sdm_dac_wb.vhd}
set_property file_type {VHDL 2008} [get_files {sdm_wb_pkg.vhd sdm_dac_wb.vhd}]
set_property top sdm_dac_wb [get_filesets sources_1]
update_compile_order -fileset sources_1
#add testbench source files
set_property sim.use_ip_compiled_libs 0 [current_project]
#add simulation files to the project
add_files -fileset sim_1 -norecurse ./tb_sdm_dac_wb.sv
update_compile_order -fileset sim_1
set_property simulator_language Mixed [current_project]
set_property top tb_sdm_dac_wb [get_filesets sim_1]
set_property top_lib xil_defaultlib [get_filesets sim_1]
set_property -name {xsim.simulate.runtime} -value {-all} -objects [get_filesets sim_1]
update_compile_order -fileset sim_1
#package the project as an IP-core
ipx::package_project -root_dir ./ -vendor user.org -library user -taxonomy /UserIP -import_files -set_current false
ipx::open_ipxact_file ./component.xml
set_property display_name {Sigma-Delta DAC (Wishbone)} [ipx::current_core]
set_property description {2nd-order CIFB sigma-delta DAC with Wishbone sample FIFO, occupancy and underrun/overrun registers} [ipx::current_core]
set_property supported_families {artix7 Production} [ipx::current_core]
set_property core_revision 1 [ipx::current_core]
ipx::create_xgui_files [ipx::current_core]
ipx::update_checksums [ipx::current_core]
ipx::check_integrity [ipx::current_core]
ipx::save_core [ipx::current_core]
#add the constraint file to the project
#(added after packaging so the board pin LOCs are not embedded in the IP)
add_files -fileset constrs_1 -norecurse ./sdm_dac.xdc
exit

























































































