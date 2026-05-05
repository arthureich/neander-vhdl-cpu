# NEANDER

## Description
VHDL implementation of a NEANDER-style educational processor for Sistemas Digitais coursework. The project includes registers, multiplexers, program counter logic, memory, ALU modules, instruction decoding, control-unit logic, top-level integration, RAM initialization, and testbenches.

## Tech Stack
- VHDL
- Digital logic / CPU architecture
- GTKWave/GHDL-style waveform artifacts

## Structure
- `NEANDER.vhdl` is the top-level processor integration.
- `Unidade de Controle.vhdl`, `Modulo de Controle.vhdl`, and `decodificador.vhdl` implement instruction/control behavior.
- `Modulo ULA.vhdl`, `ula.vhdl`, `ADD.vhdl`, `AND.vhdl`, `OR.vhdl`, `NOT.vhdl`, and `NZ.vhdl` implement ALU and flag behavior.
- `Modulo PC.vhdl`, `regPC.vhdl`, `pcadder.vhdl`, and related muxes implement program-counter flow.
- `Modulo Memoria.vhdl`, `as_ram.vhdl`, `REGISTRADOR_RDM.vhdl`, and `REGISTRADOR_REM.vhdl` implement memory access.
- `tb_*.vhdl` files are testbenches.

## How to Run
The repository contains VHDL sources and waveform/testbench artifacts, but no single verified build command was inferred.
