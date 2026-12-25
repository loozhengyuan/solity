---
title: Guides
weight: 2
---

Two workflows for working with a UART link using scriptable command-line tools.

| Guide | Purpose | Hardware |
| --- | --- | --- |
| [Capturing](capture) | Passively record bidirectional UART traffic as timestamped, plain-text BSC/1 records. | Logic analyzer (2 digital channels + `GND`) |
| [Driving](drive) | Send raw bytes to a UART device from a shell, terminal, or script. | USB-UART adapter matching target logic voltage |

## UART Basics

- **Asynchronous framing**: UART has no clock line, so both ends must match baud rate and framing (commonly `8N1`: 1 start bit, 8 data bits, no parity, 1 stop bit = 10 bits per byte). The line idles high and pulls low for each start bit.
- **TX-to-RX crossover and shared `GND`**: Connect one side's `TX` to the other's `RX` (never `TX` to `TX`), and connect `GND` across every device, adapter, and logic analyzer.
- **Logic voltage and power**: Match logic levels (typically 3.3 V or 5 V TTL; never connect a 5 V adapter to a 3.3 V target, or a TTL adapter directly to RS-232 at +/-12 V). Do not connect the adapter's `VCC`/`5V` pin to an already-powered target.
