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

# Verification Strategy

-The verification process involved:

-Analyzing the SPI Core RTL and identifying its interfaces and registers.

-Developing reusable Wishbone and SPI Pin verification components.

-Generating directed and constrained-random test scenarios.

-Monitoring bus transactions and SPI serial communication.

-Comparing actual DUT behavior against expected results using scoreboards.

-Analyzing simulation logs and functional coverage

## SPI Pin UVC

A separate SPI Pin UVC is used for pin-level verification.

It contains:

SPI Pin Transaction
SPI Pin Driver
SPI Pin Monitor
SPI Pin Scoreboard

The SPI Pin Monitor observes the SPI clock and samples MOSI data from the DUT.

The SPI Pin Driver provides MISO data to the DUT and models the behavior of an external SPI slave.

## Key Learning Outcomes

Developing a modular UVM verification environment.

Working with Wishbone bus transactions.

Building reusable drivers, monitors, and sequences.

Implementing scoreboard-based functional checking.

Developing a pin-level verification component for SPI communication.

Applying directed and constrained-random testing.

Debugging simulation mismatches and analyzing functional behavior.


## Tools and Technologies

-Cadence Xcelium
-UVM
-SystemVerilog

## Conclusion

This project provided hands-on experience in functional verification of digital hardware using SystemVerilog and UVM. It involved developing a layered verification environment, extending bus-level checking to SPI pin-level communication, and validating the SPI Core through multiple directed and randomized test scenarios
