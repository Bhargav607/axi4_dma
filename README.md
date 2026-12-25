# AXI4 DMA Engine

A memory-to-memory Direct Memory Access (DMA) engine that uses the AXI4 bus protocol. The CPU programs it through 32-bit registers, and the engine then moves the data on its own.

## Contents

- [Overview](#overview)
- [AXI4 and AXI4-Lite](#axi4-and-axi4-lite)
- [Architecture](#architecture)
- [Components](#components)
- [How a Transfer Works](#how-a-transfer-works)
- [Register Map](#register-map)
- [Design Rules and Limitations](#design-rules-and-limitations)
- [Verification Architecture](#verification-architecture)

## Overview

Without DMA, a CPU copies data by reading and writing it piece by piece, which keeps it busy for the whole copy. A DMA engine takes over this job. The CPU only provides the source address, destination address and length, starts the transfer, and is free to do other work until it completes.

## AXI4 and AXI4-Lite

AXI is part of Arm's AMBA family of on-chip bus protocols. This design uses two forms of it:

- **AXI4-Lite** is a simple version with single-beat transfers. It is used for register access.
- **AXI4** (memory-mapped) supports bursts, where one address request moves many data beats. It is used for the data transfer.

Both use five independent channels:

| Channel | Direction | Purpose |
|---|---|---|
| AR | Master to slave | Read address |
| R | Slave to master | Read data and response |
| AW | Master to slave | Write address |
| W | Master to slave | Write data |
| B | Slave to master | Write response |

Each channel uses a `VALID`/`READY` handshake. Information moves only on a clock edge where both are high.

## Architecture

![DMA block diagram](docs/images/Architecture_block_diagram.png)

The design has two paths:

- **Control path:** the CPU, the AXI4-Lite slave and the DMA controller. It decides what to transfer and when.
- **Data path:** the read master, the FIFO and the write master. It moves the data.

## Components

### Host CPU
The processor that requests the transfer. It is outside the DMA engine. It writes the configuration registers, starts the transfer and checks the status.

### AXI4-Lite Slave (Control Registers)
The CPU's window into the engine. It decodes register addresses, stores the transfer settings, passes the start command to the controller and returns the status.

### DMA Controller FSM
A finite state machine that coordinates the transfer. It checks the configuration, starts the read and write masters, tracks their progress, records errors and signals completion.

### AXI4 Read Master
Fetches data from source memory. It issues burst read addresses on AR, receives data on R and pushes it into the FIFO.

### FIFO Buffer
A first-in, first-out queue between the two masters. It lets them work at different speeds. When it is full, reading pauses. When it is empty, writing waits. This is called backpressure.

### AXI4 Write Master
Stores data in destination memory. It takes data from the FIFO, issues burst addresses on AW, sends data on W and checks the response on B.

### Source and Destination Memory
The memories outside the engine that the data is read from and written to.

### Interrupt and Status
The engine reports `BUSY`, `DONE` and `ERROR` in a status register. It can also raise an optional interrupt (IRQ) so the CPU does not need to poll.

## How a Transfer Works

1. **Configure:** the CPU writes the source address, destination address and length through AXI4-Lite.
2. **Start:** the CPU sets the START bit, and the controller activates the masters.
3. **Read:** the read master fetches a burst from source memory.
4. **Buffer:** the incoming data is stored in the FIFO.
5. **Write:** the write master drains the FIFO into destination memory. Reading and writing can overlap.
6. **Complete:** after the last write response, the engine sets `DONE` and raises the interrupt if enabled.

Together, the controller provides the decisions, the two masters handle the bus traffic, and the FIFO connects them without forcing them to run in lockstep.

## Register Map

All registers are 32 bits wide, and source and destination addresses are 32-bit.

| Offset | Name | Access | Description |
|---|---|---|---|
| `0x00` | `CTRL` | RW | bit 0: START (self-clearing), bit 1: IRQ_EN |
| `0x04` | `STATUS` | RO / W1C | bit 0: BUSY (RO), bit 1: DONE (W1C), bit 2: ERROR (W1C) |
| `0x08` | `SRC_ADDR` | RW | Source start address |
| `0x0C` | `DST_ADDR` | RW | Destination start address |
| `0x10` | `LENGTH` | RW | Transfer size in bytes |
| `0x14` | `ERR_INFO` | RO | bits 1:0: response code, bit 2: 0 = read, 1 = write |

**Access types:** RW is read/write, RO is read-only, and W1C means writing 1 clears the bit.

## Design Rules and Limitations

**Rules**

- `VALID` does not wait for `READY`, and the payload stays stable until the handshake.
- Data uses INCR (incrementing address) bursts of up to 256 beats.
- No burst crosses a 4 KB address boundary.
- A read burst starts only when the FIFO has room for it.
- A write burst starts only when its data is in the FIFO.
- `SLVERR` and `DECERR` responses set the `ERROR` flag.

**Limitations**

- Addresses and length must be aligned to the data bus width.
- Source and destination regions must not overlap.
- One transfer runs at a time.

## Verification Architecture

![Verification architecture](docs/images/verification_architecture_blocks.png)

The design is verified with a SystemVerilog/UVM testbench.

| Component | Role |
|---|---|
| Test and virtual sequencer | Selects scenarios and coordinates the agents |
| AXI4-Lite master agent | Acts as the CPU and programs the registers |
| AXI4 memory slave agents | Act as source and destination memory |
| Drivers and monitors | Drive the bus signals and observe them |
| Scoreboard | Checks that destination data matches source data |
| Assertions (SVA) | Check protocol and FIFO safety rules during simulation |
| Functional coverage | Records which scenarios have been exercised |
