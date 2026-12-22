---
title: "Orbital CubeSat C&DH"
designation: Embedded
summary: "Flight software for the command and data handling system on McGill's Orbital CubeSat, in C and FreeRTOS."
role: C&DH member
period: "Sep 2025 — present"
status: ongoing
stack: [C, FreeRTOS, TMS570, SPI, Reliance Edge, CMake]
order: 11
featured: true
---

## What it is

I'm in the Command & Data Handling (C&DH) division of McGill Rocket Team's Orbital CubeSat, with 4 other people. We build the computer that takes in data from the rest of the satellite.

The flight computer is a TMS570LS0714PZQ running FreeRTOS. We develop on a TMS570LS1224 board, which is very similar.

## What I do

I write flight software and drivers in C. That includes drivers to read and write SPI memory, and setting up the Reliance Edge file system. I also help with our DevOps workflows.

The flight code is private, but my [base project for FreeRTOS on the TMS570LS0714](https://github.com/lpuv/TMS570LS0714-freertos-cmake) is public, if you would like to use CMake with it.

## What's hard

You can't plug in a debugger once it's in space, so everything has to be tested before then. There's also a fixed amount of memory to work with.

The two chips also have different pins and peripherals, so a driver that works on the development board can still be wrong on the real one. We ran into this with the MIBSPI pins.
