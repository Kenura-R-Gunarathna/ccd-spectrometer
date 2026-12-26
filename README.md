# CCD Spectrometer

[![The spectrometer board in 3D](pcb/images/board.webp)](https://krag.lk/projects/ccd-spectrometer/)

A complete instrument that turns light into a spectrum on your screen: a circuit board, the firmware for its STM32H743 chip, and a program for the PC. A TCD1304 line sensor measures the light at 3,648 points.

![The PC program with sample data](images/ccd-monitor.webp)

*The PC program, shown with sample data.*

## What is where

| Folder | What it holds |
|---|---|
| [`pcb/`](pcb/) | The board, in KiCad, with notes on every connector |
| `Core/`, `USB_DEVICE/`, `TCD1304_CCD.ioc` | The firmware, for STM32CubeIDE |
| [`ccd_monitor/`](ccd_monitor/) | The PC program, in Python |
| `other_projects/` | Projects by other people, kept for reference under their own licences |

## Run the PC program

You need [uv](https://docs.astral.sh/uv/). Connect the board over USB, then:

```sh
cd ccd_monitor
uv sync
uv run main.py
```

Choose the port and press Connect. For wavelengths instead of pixel numbers, enter two known lines under Analysis.

## How it works

Four timers in the chip make the sensor's clocks and start the 16-bit converter for each point. The readings go straight to memory and then to the PC over USB. There are three modes: fast, one shot at a time, and long exposure for weak light.

The sensor sits on its own small board, which isn't part of this repository.
