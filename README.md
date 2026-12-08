# SPI-Core-UVM-verification
## Overview

This project presents the functional verification of an SPI (Serial Peripheral Interface) Core using UVM (Universal Verification Methodology).The verification environment verifies the SPI Core at both the Wishbone bus/register level and the SPI pin level.
A dedicated SPI Pin UVC is also developed to monitor MOSI and provide MISO responses to the DUT, allowing SPI pin-level behavior to be verified separately from the Wishbone interface.

## Verification Environment

The verification environment is developed using UVM.

The main components include:

Transaction
Sequencer
Driver
Monitor
Scoreboard
Test Sequences
SPI Pin UVC (slave)

## DUT Overview

The Design Under Test (DUT) is a Simple SPI Master Core featuring:

Wishbone bus interface

SPI Control Register (SPCR)

SPI Extension Register (SPER)

Slave Select register

Transmit and Receive FIFOs

SPI clock generation and clock divider

MOSI and MISO interfaces

##DUT Overview

The Design Under Test (DUT) is a Simple SPI Master Core featuring:

Wishbone bus interface

SPI Control Register (SPCR)

SPI Extension Register (SPER)

Slave Select register

Transmit and Receive FIFOs

SPI clock generation and clock divider

MOSI and MISO interfaces

Interfaces

Wishbone Interface

Clock and reset

Cycle and strobe control

Read/write control

Address and data signals

Acknowledgement and interrupt signals

SPI Interface

SCK – Serial Clock

MOSI – Master Out Slave In

MISO – Master In Slave Out

SS – Slave Select

UVM Verification Architecture

The verification environment consists of the following components:

Wishbone Agent

Transaction

Sequencer

Driver

Monitor

Responsible for generating and monitoring register read/write transactions through the Wishbone interface.

SPI Pin UVC

A separate SPI Pin UVC was developed to extend verification from the bus level to the serial interface.

Its components include:

SPI Pin Transaction

SPI Pin Driver

SPI Pin Monitor

SPI Pin Scoreboard

The pin driver models an external SPI slave by providing MISO responses, while the pin monitor observes MOSI activity and reconstructs transmitted data bytes.

Additional UVM Components

UVM Environment

Base Test and Directed Tests

Sequences

Scoreboard

Functional Coverage Collector

Verification Strategy

The verification process involved:

Analyzing the SPI Core RTL and identifying its interfaces and registers.

Developing reusable Wishbone and SPI Pin verification components.

Generating directed and constrained-random test scenarios.

Monitoring bus transactions and SPI serial communication.

Comparing actual DUT behavior against expected results using scoreboards.

Analyzing simulation logs and functional coverage.

Test Scenarios and Results

Test

Verification Objective

Status

SPI Reset Test

Verify default register values after reset

PASS

SPI Register Test

Verify SPCR, SPER, and Slave Select register read/write operations

PASS

SPI Random Test

Evaluate the DUT using randomized register transactions

FAIL

SPI Enable/Disable Test

Verify SPI module enable and disable functionality

PASS

SPI FIFO Fill Test

Exercise transmit FIFO filling operations

Implemented

SPI Loopback Test

Verify MOSI transmission and loopback reception

PASS

SPI Full-Duplex Test

Verify simultaneous MOSI transmission and MISO reception

PASS

SPI Multi-Byte Transfer Test

Verify consecutive SPI data transfers

PASS

Random Test Analysis

The random test initially reported scoreboard mismatches because unconstrained stimulus generated unsupported or invalid register accesses and transaction combinations not fully handled by the reference model.

This highlighted the need for improved stimulus constraints and reference-model handling. The observed mismatches were not established as functional defects in the DUT.

Multi-Byte Transfer

Four consecutive SPI transfers were verified:

Transmitted (MOSI)

Received (MISO)

0x12

0xA1

0x34

0xB2

0x56

0xC3

0x78

0xD4

All four transfers completed with the expected received responses.

Tools and Technologies

SystemVerilog

Universal Verification Methodology (UVM)

Verilog

Cadence Xcelium

Wishbone Bus

SPI Protocol

Project Structure

SPI-Core-UVM-Verification/
│
├── env/          # UVM environment and components
├── rtl/          # SPI Core RTL
├── seq/          # UVM sequences
├── tb/           # Testbench and interface files
├── tests/        # Directed and random tests
│
├── Commands      # Simulation commands
├── run           # Run script
├── spi_pkg       # UVM package
└── xrun          # Xcelium simulation script

Key Learning Outcomes

Developing a modular UVM verification environment.

Working with Wishbone bus transactions.

Building reusable drivers, monitors, and sequences.

Implementing scoreboard-based functional checking.

Developing a pin-level verification component for SPI communication.

Applying directed and constrained-random testing.

Debugging simulation mismatches and analyzing functional behavior.

## SPI Pin UVC

A separate SPI Pin UVC is used for pin-level verification.

It contains:

SPI Pin Transaction
SPI Pin Driver
SPI Pin Monitor
SPI Pin Scoreboard

The SPI Pin Monitor observes the SPI clock and samples MOSI data from the DUT.

The SPI Pin Driver provides MISO data to the DUT and models the behavior of an external SPI slave.

## Tools and Technologies

-Cadence Xcelium
-UVM

