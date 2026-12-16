# 4-bit Array Multiplier: RTL to GDSII on SKY130

[![CI](https://github.com/VW100/sky130-array-multiplier/actions/workflows/ci.yml/badge.svg)](https://github.com/VW100/sky130-array-multiplier/actions/workflows/ci.yml)

A 4-bit multiplier taken from Verilog to a manufacturable chip layout in the open-source SKY130 process, using only open-source tools. It is tested on all 256 input combinations, meets timing at 8 ns, and has no design-rule or layout-versus-schematic errors.

<p align="center">
  <img src="report/layout_whole_die.png" width="420" alt="Finished chip layout of the multiplier, 150 by 150 micrometres">
</p>

**Read more:** [full report (PDF)](report/report.pdf) · [every command, in order](docs/reproduce.md)

## Results

| Stage | Result |
|---|---|
| Simulation, before and after synthesis | All 256 input combinations correct |
| Fault check | A deliberately broken adder is caught, with 95 wrong results |
| Synthesis | 61 cells, 757 µm² |
| Timing before layout | Up to 358 MHz (typical corner) |
| Timing after layout | Meets an 8.00 ns clock with 0.36 ns to spare; up to 131 MHz |
| Layout checks | 0 DRC errors (Magic and KLayout), 0 LVS errors |
| Die size | 150 × 150 µm |

The layout took ten place-and-route runs, starting from a 3.50 ns clock and relaxing it by 0.5 ns each time until timing was met.

**Known issue:** 11 max-slew violations remain in the slowest corner, all on the reset network. The report explains why in Part D.

## Run the quick tests

These need only Icarus Verilog and Yosys, and take under a minute on Ubuntu, Debian or WSL:

```bash
git clone https://github.com/VW100/sky130-array-multiplier.git
cd sky130-array-multiplier
sudo apt-get install -y iverilog yosys
./ci/test.sh
```

The full flow to layout runs in Docker. See [docs/reproduce.md](docs/reproduce.md).

## Design notes

- `rtl/full_adder.v` uses continuous `assign` statements only.
- `rtl/mult_array.v` has 16 partial-product AND gates, exactly 12 `full_adder` instances, 8 input flip-flops and 8 output flip-flops, all with asynchronous active-low reset. The `*` operator is not used.
- Inputs are captured at one rising edge and `p` updates at the next: 2 cycles of latency and one result per clock.
- `tb/tb_mult.v` uses `*` only for the reference result, and samples `p` on the falling edge after the capture edge so RTL and gate-level runs are free of clock-to-Q races.
- `pnr/runs/` is excluded from version control because it is a large generated directory.

## Layout of the repository

| Path | Contents |
|---|---|
| `rtl/`, `tb/` | Verilog design and testbench |
| `synth/`, `sta/` | Synthesis and timing scripts, with their results |
| `pnr/` | LibreLane settings, metrics and the final GDSII file |
| `report/` | Report, figures and tool logs |
| `ci/` | Quick tests, also run by GitHub Actions |

## Contributions

Both of us worked on every part and reviewed each other's results. The full breakdown is in Section 8 of the report.

- **[Jainil Bavishi](https://github.com/jainilbavishi24):** structural RTL, exhaustive testbench and fault-injection check; Docker launcher and flow scripts; first full RTL-to-GDSII pass; block diagram and hand-worked example; GitHub Actions; the second-machine rerun that found the image dependence and the slew violations; report Parts A and B.
- **[Vaibhav Wadhwani](https://github.com/VW100):** gate-level simulation race fix; synthesis and STA on the 2026.10 image; the ten LibreLane timing-closure runs and slow-corner analysis; KLayout renderer, waveform capture and layout screenshots; image pinning and report cross-check in the flow; report Parts C and D.

Built as a course project for Digital VLSI Design at IIIT Hyderabad. This is a copy of the [original team repository](https://github.com/jainilbavishi24/DVD_A1_LUVW), with its full commit history.
