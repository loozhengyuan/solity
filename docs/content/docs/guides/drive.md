---
title: Driving
weight: 2
---

Transmits raw bytes to a UART device through a USB-UART adapter. Examples assume `9600 8N1`.

## Prerequisites

- **Hardware**: USB-UART adapter matching the target's logic voltage (for example, 3.3 V or 5 V).
- **Software**: `stty` and `xxd` (or shell `printf`), or a serial tool/library (`tio`, `picocom`, `pyserial`).

| OS | Typical Device Path | Notes |
| --- | --- | --- |
| Linux | `/dev/ttyUSB*`, `/dev/ttyACM*` | Check `ls /dev/ttyUSB* /dev/ttyACM*`. |
| macOS | `/dev/cu.usbserial-*`, `/dev/cu.usbmodem*` | Use `/dev/cu.*`, not `/dev/tty.*` (`/dev/tty.*` blocks waiting for carrier detect). |

## Sending Bytes From a Shell

Configure raw `9600 8N1` with `-echo` and write bytes while holding one file descriptor open:

```sh
{
  stty raw 9600 cs8 -cstopb -parenb clocal -crtscts -echo <&3 &&
  printf '41 54 0D' | xxd -r -p >&3 &&    # "AT\r"
  printf '41 54 49 0D' | xxd -r -p >&3    # "ATI\r"
} 3<>/dev/<adapter>
```

- **Why `&&`**: If `stty` fails (wrong device, unsupported setting, or a blocked `ioctl`), nothing is sent, so bytes never go out with the port's previous, possibly cooked, settings.

- **Why raw mode**: Default terminal drivers alter binary payloads (expanding `0x0A` to `0x0D 0x0A`, intercepting `0x11`/`0x13`, or echoing RX onto TX). `9600 cs8 -cstopb -parenb` sets `9600 8N1`; `clocal -crtscts` disables modem/hardware flow control; `raw -echo` disables output processing (`-opost`), canonical buffering (`-icanon`), signals (`-isig`), software flow control (`-ixon -ixoff`), and echo.
- **Why keep FD 3 open**: On macOS (and some USB-UART drivers), closing the last descriptor resets port attributes back to cooked defaults. One `3<>/dev/<adapter>` block works identically on macOS and Linux.
- **Hex input**: `xxd -r -p` ignores whitespace, but strip BSC/1 flags (such as `!F`, `!FP` or `!B`) first or nibbles will shift. Without `xxd`, use POSIX octal escapes (`printf '\101\124\015' >&3`), or `printf '\x41\x54\x0d' >&3` in bash/zsh.
- **Other tools**: Use `tio`/`picocom` for interactive sessions or `pyserial` (or similar) for stateful request/response scripts; they apply raw mode automatically on open.

## Pre-Configured or Restricted Ports

When a restricted shell or sandbox blocks `stty` `ioctl` calls, configure the port outside first:

- **Linux**: `stty -F /dev/<adapter> raw 9600 cs8 -cstopb -parenb clocal -crtscts -echo`
- **macOS** (hold an FD open so settings do not reset on close): `(stty raw 9600 cs8 -cstopb -parenb clocal -crtscts -echo <&3; sleep 86400) 3<>/dev/<adapter> &`

Before writing, verify with `stty -a < /dev/<adapter>` (fails if all tty `ioctl`s are blocked) and confirm `9600` (or target baud), `cs8`, `-cstopb`, `-parenb`, `clocal`, `-crtscts`, `-opost`, `-icanon`, `-echo`, `-ixon`, and `-ixoff`. Then send with the block above without its `stty` line, which would otherwise fail and stop the writes.

Require `-opost` unconditionally (macOS still prints `onlcr` alongside `-opost`, which is safe because `-opost` disables all output post-processing). Never transmit binary payloads if `opost` or `echo` is enabled.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Extra `0x0D` before `0x0A` on the wire | `opost` active (not raw) | Configure `raw` in the same FD block and verify `-opost` with `stty -a`. |
| Received bytes echoed back onto TX | `echo` enabled | Configure `-echo` in the same FD block. |
| `Resource busy` or interleaved bytes | Another process holds the port | Check `lsof /dev/<adapter>` and close stale `tio`, `picocom`, or `screen` sessions. |
| Permission denied or `ioctl` error | Missing group permissions or sandbox | Add user to `dialout`/`uucp` (Linux), or configure externally (holding an FD open on macOS). |
| Write hangs on macOS | Using `/dev/tty.*` instead of `/dev/cu.*` | Switch to `/dev/cu.usbserial-*` or `/dev/cu.usbmodem*`. |
| Target ignores frames or `!F` errors | Baud/framing mismatch, swapped TX/RX, or missing `GND` | Verify `9600 8N1`, adapter voltage, TX-to-RX crossover, and shared `GND`. |
