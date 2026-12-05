# VHDL Logic Designs

**Digital logic designs in VHDL · Kolekcja układów logiki cyfrowej w VHDL**

![License](https://img.shields.io/github/license/pi0trdotsys/VHDL-Logic-Designs)

This repository contains a collection of digital logic designs implemented using VHDL (VHSIC Hardware Description Language). These projects are intended for use in FPGA and ASIC designs and are aimed at showcasing a variety of logic designs and circuits fundamental to digital systems.

## Features
Designs are grouped in folders named after the date of the exercise, each with its testbench:
- `oct28/` - `SUM1B`, `SUMNB` (adders) and `MUL4x4` (4x4 multiplier), with testbenches `testSUMNB` and `testMUL4x4`
- `nov04/` - `CNT`, `DET`, `DET2` with testbenches `testCNT` and `testDET`
- `nov18/` - `seq_det` with testbench `seqTEST`
- `nov25/` - `ex` with testbench `exTEST`
- `dec09/` - `exALU` (plus an older version `exALUold`) with testbench `exALUTEST`
- `dec16/` - `exBRB` with testbench `exBRBTEST`

## Tech stack
- VHDL (IEEE `STD_LOGIC_1164` / `NUMERIC_STD`)

## Getting started
Requirements:
- VHDL Compiler: Any compatible VHDL compiler (e.g., Xilinx Vivado, ModelSim)
- Simulator: To run and verify testbenches (e.g., GHDL, ModelSim)

Add the design file and its `test*` testbench from a folder to your project and simulate the testbench.

## Contributing

Contributions are welcome! Please submit a pull request with a description of your changes or additions.

## Project status
Stable / low activity

## License
MIT - see [LICENSE](LICENSE)
