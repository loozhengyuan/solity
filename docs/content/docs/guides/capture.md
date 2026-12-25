---
title: Capturing
weight: 1
---

Passively records a bidirectional UART link with a logic analyzer and `sigrok-cli` into timestamped, plain-text [BSC/1](#output-format-bsc1) records. Examples assume `9600 8N1`.

## Prerequisites

- **Hardware**: sigrok-supported logic analyzer with 2 digital channels (`D0`, `D1` on the two TX lines) and `GND`.
- **Software**: `sigrok-cli` 0.7.2 or later (for `--protocol-decoder-jsontrace`) with the `uart` decoder (tested with libsigrokdecode 0.5.3 and the current upstream decoder), and `awk` with `fflush()` support (macOS/BSD `awk` or `gawk`). `mawk`, the default `awk` on Debian/Ubuntu, reads piped input in large blocks and holds back bytes until more trace arrives; run it as `mawk -W interactive` for live output.

Discover `<driver>` (for example, `fx2lafw`) and channel labels before capturing:

```sh
sigrok-cli --scan
sigrok-cli -d <driver> --show
```

Not all analyzers name channels `D0`/`D1` (some use `0`/`1` or `CH0`/`CH1`); substitute the names reported by `--show`.

## Output Format (BSC/1)

```text
# BSC/1
# UART 9600 8N1, A = Device A TX, B = Device B TX
# Logic analyzer at 1 MHz. Time marks the start bit. Split threshold 2083 us
1.000000 A 41 54 0D
1.004210 B 0D 0A 4F 4B 0D 0A
2.104512 B 00!F
```

- Lines starting with `#` are comments/metadata (starting with `# BSC/1`); readers ignore comments and blank lines.
- Each record is `<seconds>.<microseconds> <source> <HEX> [...]`: start-bit timestamp of the first byte, case-sensitive source label, and uppercase hex bytes (optional flags in alphabetical order: `!F` = framing error, `!P` = parity error, `!FP` = both, `!B` = break condition such as `00!B`).
- A new record begins on source change or when the start-bit gap exceeds `gap` microseconds. Records are time-grouped bursts, not protocol frames; concatenate a source's records in file order to recover its stream.
- Files are append-only: a final line without a newline is still open. `tail -f` shows flushed bytes live, while strict BSC/1 parsers ignore an unterminated line until the next record starts or the capture stops cleanly.

## Converter Script (`uart2bsc.awk`)

`uart2bsc.awk` converts `sigrok-cli`'s JSON trace into single-line BSC/1 records and calls `fflush()` after every byte so watchers see bytes as they arrive. Save as `uart2bsc.awk`:

```awk
# sigrok-cli UART JSON trace on stdin, BSC/1 records on stdout.
# -v rx=<source> -v tx=<source> name the sources; -v gap=<us> is the split threshold.
BEGIN { if (rx == "") rx = "A"; if (tx == "") tx = "B"; if (gap == "") gap = 2083 }
!/"ph": "B"/ { next }
{
  match($0, /"ts": [0-9.]+/); t = int(substr($0, RSTART + 6, RLENGTH - 6) + 0.5)
  match($0, /"tid": "[^"]+"/); split(substr($0, RSTART + 8, RLENGTH - 9), k, " ")
  match($0, /"name": "[^"]+"/); n = substr($0, RSTART + 9, RLENGTH - 10)
  if (k[1] == "RX") s = rx
  else if (k[1] == "TX") s = tx
  else next
  d = k[2] == "" || k[2] == "data"   # data row: "RX" in libsigrokdecode 0.5.3, "RX data" later
  if (d && n == "Start bit") { if (s == cur) open = 0; start[s] = t }
  else if (d && n ~ /^[0-9A-F][0-9A-F]$/) { put(s, (s in start) ? start[s] : t, n); delete start[s] }
  else if (d && n == "Stop bit") { if (s == cur) frame = 0 }
  else if (s == cur && frame && t - last <= gap && n == "Frame error") fe = 1
  else if (s == cur && frame && t - last <= gap && n == "Parity error") pe = 1
  else if (s == cur && open && t - last <= gap && n == "Break condition") brk = 1
}
END { if (cur != "") { end_byte(); print "" } }
function end_byte() {
  if (brk) printf "!B"
  else if (fe || pe) printf "!%s%s", fe ? "F" : "", pe ? "P" : ""
  fe = pe = brk = open = frame = 0
}
function put(s, t, h) {
  end_byte()
  if (s != cur || t - last > gap) {
    if (cur != "") print ""
    printf "%d.%06d %s", int(t / 1000000), t % 1000000, s
    cur = s
  }
  printf " %s", h; last = t; open = frame = 1; fflush()
}
```

- Options (defaults): `-v rx=A` (`D0` label), `-v tx=B` (`D1` label), `-v gap=2083` (split threshold in `us`).
- Split threshold for 2 byte-times: `gap_us = 2 * (bits_per_byte / baud) * 1000000` (`10` bits for `8N1` gives `2083 us` at 9600 baud; use `11` for `8E1`/`8N2`, and pass `data_bits`/`parity`/`stop_bits`/`invert_rx`/`invert_tx` to `-P uart:...`).
- A `Frame error` or `Parity error` is attributed to a byte only if it arrives before that byte's `Stop bit`, so a noise glitch after a good byte (reported as a frame error with no start bit) is not attributed to it.
- `!F`/`!P`/`!B` attribution assumes half-duplex exchanges; during overlapping full-duplex traffic, a byte completing on the other channel before a stop-bit warning arrives can skip that warning.

## Recording a Capture

The `uart` decoder names its two input lanes `rx` and `tx` even though both probes tap TX lines; `uart2bsc.awk` maps them to `A` and `B`.

### Interactive (Foreground)

Run in a terminal and stop with `Ctrl-C`:

```sh
{
  printf '# BSC/1\n# UART 9600 8N1, A = Device A TX, B = Device B TX\n# Logic analyzer at 1 MHz. Time marks the start bit. Split threshold 2083 us\n'
  sigrok-cli -d <driver> --config samplerate=1m --continuous -C D0,D1 \
    -P uart:rx=D0:tx=D1:baudrate=9600 \
    -A uart=rx-start:tx-start:rx-data:tx-data:rx-parity-ok:tx-parity-ok:rx-parity-err:tx-parity-err:rx-stop:tx-stop:rx-warnings:tx-warnings:rx-break:tx-break \
    --protocol-decoder-jsontrace 2>capture.err |
    (trap '' INT TERM; exec awk -v rx=A -v tx=B -v gap=2083 -f uart2bsc.awk)
} > capture.bsc
```

- **One decoder + `--protocol-decoder-jsontrace`**: Keeps both lines labeled (`RX`/`TX`) and in chronological order; two decoders or plain-text `-A` output do not.
- **`-A` classes**: The list works with libsigrokdecode 0.5.3 and newer decoders, which name some classes differently. It includes `rx-parity-ok` because 0.5.3 reports stop bits in that class (newer decoders use `rx-stop`), and `rx-warnings` is a class in 0.5.3 and a row in newer decoders.
- **`trap '' INT TERM` before `awk`**: Keeps `awk` alive when `SIGINT`/`SIGTERM` stops `sigrok-cli`, so it drains buffered input and runs `END` to flush flags and the final newline.
- **`samplerate=1m`**: 1 MHz gives `1 us` precision and >100x oversampling at 9600 baud (use at least 10x baud for faster links).
- **`2>capture.err`**: Keeps `sigrok-cli` errors visible instead of hiding failures behind pre-written headers.

### Scripted / Non-Interactive

Do not background `sigrok-cli --continuous` directly with `&`: it exits immediately on stdin EOF (such as `/dev/null`), and background jobs ignore `SIGINT`.

- **Fixed duration (simplest)**: Replace `--continuous` with `--time <ms>` (for example, `--time 5000`); it ignores `/dev/null` stdin and exits cleanly on its own.
- **Background (FIFO)**: When duration is unknown, keep `sigrok-cli`'s stdin open with a FIFO and close the writer to stop cleanly:

```sh
mkfifo capture.ctl
{
  printf '# BSC/1\n# UART 9600 8N1, A = Device A TX, B = Device B TX\n# Logic analyzer at 1 MHz. Time marks the start bit. Split threshold 2083 us\n'
  sigrok-cli -d <driver> --config samplerate=1m --continuous -C D0,D1 \
    -P uart:rx=D0:tx=D1:baudrate=9600 \
    -A uart=rx-start:tx-start:rx-data:tx-data:rx-parity-ok:tx-parity-ok:rx-parity-err:tx-parity-err:rx-stop:tx-stop:rx-warnings:tx-warnings:rx-break:tx-break \
    --protocol-decoder-jsontrace < capture.ctl 2>capture.err |
    (trap '' INT TERM; exec awk -f uart2bsc.awk)
} > capture.bsc &
capture=$!
exec 4>capture.ctl      # keep stdin open
# ... wait briefly for capture startup, trigger or drive traffic, then wait for replies ...
# ... start any background helper with 4>&- (for example, `(...) 4>&- &`) ...
exec 4>&-               # send EOF to sigrok-cli so awk drains and flushes
wait "$capture"
rm -f capture.ctl
```

Background jobs started while FD 4 is open inherit the FIFO's write end, so `exec 4>&-` no longer delivers EOF and the capture keeps running until they exit (for example, the `sleep 86400` port holder from [Driving](../drive#pre-configured-or-restricted-ports)). Start them with `4>&-`, and wait on `$capture` alone, because a bare `wait` also waits for every other job.

## Troubleshooting

Watch live output with `tail -f capture.bsc` (bytes appear on the current unfinished line), and check `capture.err` first if nothing arrives.

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| File only contains `#` headers | Wrong `<driver>`/channels, stdin EOF under `--continuous`, Linux USB permissions, or idle link | Check `capture.err`, verify `--scan`/`--show`, configure sigrok `udev` rules on Linux, use `--time` or a FIFO non-interactively, and confirm wiring and `GND`. |
| Frequent `!F` flags | Baud/framing mismatch or floating ground | Check baud rate and framing options, shared `GND`, and logic voltage levels. |
| Sources `A` and `B` swapped | `D0` and `D1` reversed | Swap probes, or swap `-v rx=`/`-v tx=` and header labels. |
| FIFO capture does not stop after `exec 4>&-` | A background job inherited FD 4 | Start helpers with `4>&-` and use `wait "$capture"`, not a bare `wait`. |
| Bytes appear late or only after stopping | `mawk` block-buffers piped input | Use `mawk -W interactive`, macOS/BSD `awk`, or `gawk`. |
| Last record missing newline or `!F`/`!P`/`!B` | Killed with `SIGKILL` | Stop with `Ctrl-C` (foreground) or `exec 4>&-; wait "$capture"` (FIFO). |
