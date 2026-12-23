# STM32 CAN Practice

CAN bus exercises for the NUCLEO-F303ZE board, written in C with the STM32 HAL. The CAN controller runs in loopback mode, so `main` needs only one board and no transceiver.

## How it works

Pressing the blue user button sends three frames, 50 ms apart:

| ID | Type | Result |
| --- | --- | --- |
| `0x123` | Remote | LD1 lights for 100 ms |
| `0x123` | Data (4 bytes) | LD2 lights for 100 ms |
| `0x789` | Remote | Rejected by the hardware filter |

Reception is interrupt-driven through FIFO0. The main loop turns the LEDs off, so the interrupt handler never blocks.

## Branches

| Branch | Content |
| --- | --- |
| `main` | Loopback exercise described above |
| `recibidor` | Node that offers message `0x134` every second and answers remote requests |
| `CAN_FINAL` | Earlier draft of `recibidor` |

## Project structure

```text
Core/Src/main.c             Filter, transmission, reception and main loop
Core/Src/can.c              CAN peripheral configuration
Drivers/                    STM32 HAL and CMSIS
Practica1_IoT_Julio.ioc     STM32CubeMX configuration
```

## Build and flash

1. Clone the repository.
2. In STM32CubeIDE, choose **File > Import > Existing Projects into Workspace** and select the folder.
3. Connect the board by USB.
4. Build the project and choose **Run**.
