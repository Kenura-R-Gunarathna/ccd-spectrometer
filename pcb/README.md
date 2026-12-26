# Spectrometer board

A two-layer KiCad 10 board that holds the DevEBox STM32H743VIT6 module ([STM32H7XX M](https://stm32-base.org/boards/STM32H743VIT6-STM32H7XX-M.html)), brings out all of its pins, and connects the TCD1304 sensor board.

![The board in 3D](images/board.webp)

| Front | Back |
|---|---|
| ![Front](images/front.webp) | ![Back](images/back.webp) |

## Please read before ordering

This is **V1.1, redrawn from photos** of the working V1.0 board (Jan 2026). V1.1 itself has not been made or tested yet. Two things differ from V1.0:

- **Header spacing.** The two module headers are now 35.56 mm apart, as in the maker's drawing. On V1.0 they are about 35.1 mm apart (measured from photos), so the module is a tight fit.
- **One label.** Pin 4 of J2 and J4 is **+3.3V** on the module. V1.0 has "GND" printed there. Don't connect ground to that pin.

Check these against a V1.0 board first:

- **VDD of the sensor** (J7 pin 2, R1, C1, C2) is not joined to a supply in this file, because the photos don't show whether it goes to +5V or +3.3V.
- The transistor stage follows the usual circuit for this sensor. The photos show only some of its lines.

Print the front at 100% and lay the module on it before you order boards.

## Connectors

| | |
|---|---|
| J2, J3 | Sockets for the module |
| J1, J4 | The same pins, for wires and probes |
| J5 OSCI OUT | Sensor signal after the transistor, also on PA3 |
| J6 | 5 V supply |
| J7 CCD_IN | Sensor board: signal, VDD, GND, ICG, M, SH, VDDA, GND |
| J8 CCD_OUT | Sensor signal before the transistor |

| Sensor line | Pin | Timer |
|---|---|---|
| ICG_CLK | PA0 | TIM2 |
| SH_CLK | PA2 | TIM5 |
| M_CLK | PA6 | TIM3 |
| Signal | PA3 | ADC1 |

Don't feed 5 V at J6 while the module is also powered over USB. The module joins the two directly.

The sensor sits on a separate small board that isn't part of this design.
