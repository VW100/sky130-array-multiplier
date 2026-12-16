# Reproduce the full flow

Every command behind the results, in order. For a quick check that needs no chip tools, see the [README](../README.md#run-the-quick-tests).

## Tool versions

All results were produced with IIC-OSIC-TOOLS 2026.10: Icarus Verilog 14.0 (devel), GTKWave v4.0.0-prealpha, Yosys 0.70, OpenSTA 3.1.0, LibreLane 3.1.0.dev3, KLayout 0.30.12. [`run-osic.sh`](../run-osic.sh) pins this image by digest:

```
hpretl/iic-osic-tools:2026.10@sha256:306585de35d198e70ea58950f77147c86f56c698726a19afea9f1c83009557be
```

Other builds still pass every check but give different numbers. With an older cached image (digest `b87b3f…`) synthesis gave 63 cells and T_min = 2.60 ns, and the 8.00 ns layout had 1,901 instances with 1.585 ns setup slack. To try another image anyway, set `OSIC_IMAGE` before calling `run-osic.sh`; `run_flow.sh` prints a warning when the image version is not 2026.10.

## Environment

On Ubuntu, Debian or WSL 2, install Docker once and let the current user use it:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker            # or restart the shell / `wsl --shutdown` on Windows
docker run --rm hello-world
```

Clone the repository and start a shell in the tools container. [`run-osic.sh`](../run-osic.sh) mounts the repository at `/foss/designs/mult4_2023102045`, so every generated file stays on the host:

```bash
git clone https://github.com/VW100/sky130-array-multiplier.git
cd sky130-array-multiplier
./run-osic.sh                      # interactive shell
./run-osic.sh ./run_full_flow.sh   # or run the whole flow and exit
```

All commands below are run inside the container from the repository root. Select the SKY130 PDK first. Current images provide the selector as a sourceable script; older images provide `sak-pdk`:

```bash
source /foss/tools/sak/sak-pdk-script.sh sky130A    # older images: sak-pdk sky130A
echo $PDK_ROOT $PDK                                   # /foss/pdks sky130A
```

## Commands run, in order

### Part A: RTL design and verification

```bash
iverilog -g2012 -o sim tb/tb_mult.v rtl/full_adder.v rtl/mult_array.v
vvp sim | tee report/rtl_simulation.log          # PASS: 256 vectors checked, 0 errors
gtkwave mult.vcd                                  # A=10, B=7 at 3360-3375 ns
```

Fault-injection check: temporarily change `sum` to `a ^ b`, rerun, confirm FAIL, then restore the RTL. [`check_fault_injection.sh`](../check_fault_injection.sh) does exactly this and restores the file automatically:

```bash
./check_fault_injection.sh                        # FAIL: 256 vectors checked, 95 errors
```

### Part B: Logic synthesis

```bash
yosys -c synth/synth.tcl | tee report/synthesis.log
CELLS=$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/verilog
iverilog -g2012 -DFUNCTIONAL -DUNIT_DELAY=#1 -o gls \
  tb/tb_mult.v $CELLS/primitives.v $CELLS/sky130_fd_sc_hd.v synth/mult_array_netlist.v
vvp gls | tee report/gls_simulation.log           # PASS: 256 vectors checked, 0 errors
```

### Part C: Static timing analysis

[`sta/sta.tcl`](../sta/sta.tcl) uses a 10 ns clock unless `CLOCK_PERIOD` is set in the environment.

```bash
sta sta/sta.tcl | tee report/sta_10ns.log                         # worst slack 7.21 ns
CLOCK_PERIOD=2.79 sta sta/sta.tcl | tee report/sta_tmin.log       # worst slack 0.00 ns (+0.003)
```

T_min = 10.00 − 7.21 = 2.79 ns, so F_max = 358.42 MHz. `sta/mult_array_timing.rpt` holds the critical-path report at 2.79 ns.

[`run_flow.sh`](../run_flow.sh) runs the PDK selection and every command in Parts A–C (up to the 10 ns STA) in one go.

### Part D: Physical design

The first LibreLane period is ceil_0.5(1.2 × 2.79 ns = 3.348 ns) = 3.50 ns. Each attempt was run from `pnr/` after changing only `CLOCK_PERIOD` in [`pnr/config.json`](../pnr/config.json); the period was increased by 0.5 ns after every run with setup violations.

```bash
cd pnr
librelane config.json   # 3.50 ns: setup WNS -2.546 ns
librelane config.json   # 4.00 ns: setup WNS -2.027 ns
librelane config.json   # 4.50 ns: setup WNS -1.527 ns
librelane config.json   # 5.00 ns: setup WNS -1.027 ns
librelane config.json   # 5.50 ns: setup WNS -0.527 ns
librelane config.json   # 6.00 ns: setup WNS -0.037 ns
librelane config.json   # 6.50 ns: setup WNS -0.205 ns
librelane config.json   # 7.00 ns: setup WNS -0.116 ns
librelane config.json   # 7.50 ns: setup WNS -0.138 ns
librelane config.json   # 8.00 ns: setup WNS +0.362 ns; final successful run
```

The final run's artifacts were copied into the submission paths, the layout screenshots were rendered with KLayout, and the report was rebuilt:

```bash
cp runs/RUN_2026-10-17_20-33-54/final/metrics.json metrics.json
cp runs/RUN_2026-10-17_20-33-54/final/gds/mult_array.gds mult_array.gds
cd ..
klayout -zz -r render_layout.py                   # report/layout_whole_die.png, report/layout_zoomed.png
./verify_submission.sh
```

The report source is [`report/report.tex`](../report/report.tex). The container has no LaTeX, so it was built on the host with [Tectonic](https://tectonic-typesetting.github.io/) (`pdflatex` twice works equally well):

```bash
tectonic report/report.tex                        # or: pdflatex -output-directory report report/report.tex (twice)
```

[`run_full_flow.sh`](../run_full_flow.sh) repeats Parts A–D using the period currently in `pnr/config.json`, copies the final artifacts, redraws both layout screenshots and then runs [`verify_submission.sh`](../verify_submission.sh). The preflight checks that every deliverable is present and passing, prints any max-slew/cap/fanout violations as non-blocking warnings, and fails if the numbers quoted in `report/report.tex` (cell count, T_min, final period, PnR instance count, setup slack, slew count) no longer match the regenerated files. The PDF itself still has to be rebuilt on the host as shown above.
