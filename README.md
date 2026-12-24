<div align="center">

# VHDL Logic Designs

**Digital circuits in VHDL, from a one-bit adder to a simple 8-bit processor, for people learning hardware description.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/VHDL-Logic-Designs/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/VHDL-Logic-Designs/actions/workflows/ci.yml)
![VHDL-93](https://img.shields.io/badge/VHDL-93-543978)
[![License](https://img.shields.io/github/license/pi0trdotsys/VHDL-Logic-Designs)](LICENSE)

[Report a problem](https://github.com/pi0trdotsys/VHDL-Logic-Designs/issues)

</div>

A set of exercises in VHDL (VHSIC Hardware Description Language) that shows the basic building blocks used in FPGA and ASIC projects. Each folder is one exercise, named after its date, and the exercises get harder: adders and a multiplier, a counter, state machines that look for a bit pattern, and finally a small processor with its own instructions. Almost every circuit has a testbench, so you can run it in a simulator without any hardware.

## Features

- **Arithmetic:** a one-bit full adder and two circuits built from it, an adder of any width and a 4x4-bit multiplier.
- **Counter:** 8 bits with an asynchronous reset.
- **Sequence detectors:** state machines that recognize a pattern of bits in the input signal.
- **8-bit processor:** eight registers, RAM, program memory, and in the later version an arithmetic logic unit (ALU) with a status register.
- **Testbenches:** ready input signals for the simulator, so you only have to look at the waveforms.
- **Plain VHDL-93:** only the standard `STD_LOGIC_1164` and `NUMERIC_STD` libraries, so a simulator is all you need.

## Getting started

You need a VHDL simulator, for example [GHDL](https://ghdl.github.io/ghdl/), ModelSim or Xilinx Vivado. In ModelSim or Vivado, add the design file and its testbench to a project and simulate the testbench.

### Install

On Ubuntu and Debian, GHDL and the GTKWave waveform viewer are in the standard packages:

```bash
sudo apt-get install ghdl gtkwave
git clone https://github.com/pi0trdotsys/VHDL-Logic-Designs.git
cd VHDL-Logic-Designs
```

### Simulate a circuit

Example for the 8-bit adder:

```bash
cd oct28
ghdl -a --std=93c SUM1B.vhd SUMNB.vhd testSUMNB.vhd
ghdl -e --std=93c testSUMNB
ghdl -r --std=93c testSUMNB --stop-time=1us --wave=testSUMNB.ghw
gtkwave testSUMNB.ghw
```

For the other circuits, change the folder, the list of files and the name of the testbench. `--stop-time` is needed because the clock in most testbenches never stops.

| Folder | Files, in this order | Testbench |
|---|---|---|
| `oct28` | `SUM1B.vhd SUMNB.vhd testSUMNB.vhd` | `testSUMNB` |
| `oct28` | `SUM1B.vhd MUL4x4.vhd testMUL4x4.vhd` | `testMUL4x4` |
| `nov04` | `CNT.vhd testCNT.vhd` | `testCNT` |
| `nov04` | `DET.vhd testDET.vhd` | `testDET` |
| `nov18` | `seq_det.vhd seqTEST.vhd` | `seqTEST` |
| `nov25` | `ex.vhd exTEST.vhd` | `exTEST` |
| `dec09` | `exALU.vhd exALUTEST.vhd` | `exTEST` |

Compile each folder separately, because the processor is called `ex` in every version.

## Designs

| File | What it is |
|---|---|
| `oct28/SUM1B.vhd` | one-bit full adder |
| `oct28/SUMNB.vhd` | adder of any width (8 bits by default), a chain of `SUM1B` |
| `oct28/MUL4x4.vhd` | multiplier of two 4-bit numbers, made of twelve `SUM1B` |
| `nov04/CNT.vhd` | 8-bit counter with reset |
| `nov04/DET.vhd` | detector of the sequence 0110 |
| `nov04/DET2.vhd` | the same detector split into two processes, unfinished |
| `nov18/seq_det.vhd` | detector of the sequence 1010, with named states |
| `nov25/ex.vhd` | processor: 7 instructions, 8 registers, 32 bytes of RAM, 32 words of program memory |
| `dec09/exALU.vhd` | the same processor with an ALU and a status register, 21 instructions |
| `dec09/exALUold.vhd` | earlier version of the ALU, with instruction codes but without the calculations |
| `dec16/exBRB.vhd` | next version of the processor, unfinished |

The processor needs two clock cycles per instruction: one to fetch it and one to execute it. The program is written directly in the `ROM` constant. In `dec09/exALU.vhd`, comments in Polish explain what each instruction does.

## Tech stack

- VHDL-93 with the IEEE `STD_LOGIC_1164` and `NUMERIC_STD` libraries
- GHDL for syntax checks in GitHub Actions

## Development

Contributions are welcome: send a pull request with a description of what you changed or added. GitHub Actions checks the syntax of the designs with `ghdl -s --std=93c`. It does not run the simulations.

## Project status

Finished set of exercises, with low activity. Known limitations: `nov04/DET2.vhd` and `dec16/exBRB.vhd` are unfinished and do not compile, and in every version of the processor the branch instruction `B` does not jump yet.

## License

MIT, see [LICENSE](LICENSE).
