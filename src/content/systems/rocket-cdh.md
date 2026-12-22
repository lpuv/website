---
title: "Orbital CubeSat C&DH"
designation: Embedded
summary: Firmware for the command and data handling system on McGill's Orbital CubeSat. FreeRTOS on a TMS570.
role: C&DH member
period: "Sep 2025 — present"
status: ongoing
stack: [C, FreeRTOS, TMS570, SPI, Reliance Edge, CMake]
order: 11
featured: true
---

## What it is

The C&DH division builds the command and data handling system for McGill's Orbital CubeSat (OCS). The flight MCU is a TMS570LS0714PZQ. We develop on a TMS570LS1224 dev board, which is close enough to bring up drivers and far enough that the board config has to be swappable.

I'm one of five people in the division. I write flight software and drivers in C, work on how data gets in from the other subsystems, and look after our DevOps workflows.

## What's in the repo

FreeRTOS runs the scheduler. The repo has the HAL and board configs, a NOR flash driver, a diagnostic service, and tests that run on the board. The `dev` branch carries the TMS570LS1224 configs; the flight MCU config is meant to be a swap, not a rewrite.

My part includes drivers that sit on top of the manufacturer's and read and write SPI memory, and setting up Reliance Edge, the file system that goes on it.

The flight repository is private (McGill Rocket Team). The [FreeRTOS and CMake base project](https://github.com/lpuv/TMS570LS0714-freertos-cmake) I made for the chip is public.

## What's hard

The spacecraft is not a server. The memory budget is fixed, the watchdog will reset you, and you can't debug it after launch. The test campaign has to prove the behavior before the hardware is gone.

The dev board is not the flight MCU. The pin muxing and peripheral set are different, so a driver that works on the desk can still be wrong on the flight target. We hit that with MIBSPI muxing.

## What I'd change

I'd bring the flight MCU config into CI earlier, so the dev-board assumptions fail on a desk instead of in integration.
