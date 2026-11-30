---
title: Startup & Clock
weight: 1
---

Before any other traffic, the Module announces itself and exchanges timestamps with the Door Lock. This handshake runs at power up, after a Module reboot, and again when the Module's clock is corrected.

## Power Up

The Module emits [`0x0F`](../../reference/0x0F), waits about 300 ms, then sends the [`0x05`](../../reference/0x05) init request stamped with its clock. The Door Lock answers with [`0x09`](../../reference/0x09), which carries a 16-byte device identifier, and the Module closes the handshake with [`0x89`](../../reference/0x89), stamped with its clock.

```mermaid
sequenceDiagram
    participant M as Module
    participant L as Door Lock
    M-->>L: 0x0F Power up (never acknowledged)
    Note over M: ~300 ms
    M->>L: 0x05 Init request (+ timestamp)
    L->>M: 0x09 Init response (+ device identifier)
    M->>L: 0x89 Acknowledgement (+ timestamp)
    Note over L: Wait at least 100 ms
```

From a capture of the real Door Lock, with timestamps decoding to 2026-06-23 09:37:09:

```
TX  FF FF FF 48 05 0F 11 01 10 01 37                                    0x0F  Power up
      ~300 ms later
TX  FF FF FF 48 0A 05 EA 07 06 17 09 25 09 11 01 66                     0x05  Init request
RX  FF 48 12 09 01 48 47 44 4C 30 30 30 30 30 30 58 58 58 00 00 00 63   0x09  Device "HGDL000000XXX"
TX  FF FF FF 48 0A 89 EA 07 06 17 09 25 09 11 01 EA                     0x89  Acknowledgement
```

Points for an implementation of the Door Lock:

- `0x0F` is sent whether or not a Door Lock is attached, and is never acknowledged.
- Without a `0x09`, the Module repeats the `0x0F` and `0x05` pair up to four times in total, about 900 ms apart, then stops. A `0x09` that arrives later is still acknowledged with `0x89`.
- The Module ignores a frame that arrives immediately after the power-up `0x89`. Wait at least 100 ms before sending the next frame.
- When the identifier in `0x09` was changed, the serial number shown in the App did not change, so the App does not take its serial number from this packet.

## Reboot

The Door Lock can reboot the Module by sending [`0x04`](../../reference/0x04), which the Module does not acknowledge. About 2.2 s later the Module runs the power-up sequence above. It keeps its pairing across the reboot, but its clock goes back to an earlier time (see [Clock](#clock)). From the emulator:

```
RX  FF 48 01 04 05                                                      0x04  Reboot
      ~2.2 s later
TX  FF FF FF 48 05 0F 11 01 10 01 37                                    0x0F  Power up
TX  FF FF FF 48 0A 05 EA 07 0B 1C 10 37 12 11 01 92                     0x05  Stamped 16:55:18, an earlier time
```

## Clock

The Module stamps [`0x05`](../../reference/0x05), [`0x89`](../../reference/0x89), [`0x8A`](../../reference/0x8A) and [`0x64`](../../reference/0x64) with its own wall clock, using the 7-byte [Timestamp](../../reference/#timestamp) encoding. The clock is read each time a frame is sent, so the `0x89` is not an echo of the `0x05`. The Door Lock does not send the time to the Module.

When the Module restarts, its clock does not carry on from where it stopped. It goes back to a saved time:

- In one session, it went back to 2026-07-18 11:00:02 after every power cycle.
- In another, it went back to 2026-11-28 16:55:18 after every `0x04` reboot, the timestamp of the last `0x64` before the first such reboot.
- In a third, the Module was paired twice while attached to the emulator, each time with the App's `0x64` and the [`0x06`](../../reference/0x06) in the same second. After the first pairing, a `0x04` reboot went back to 2 s after it. After the second, two power cycles of the Module, by then attached to the real Door Lock and 6 min apart, both went back to 2 s after it. An App disconnect `0x64` and a `0x64` with byte 10 set, sent a few seconds after the second pairing, did not change it.

The saved time therefore changes. Because the App connection and the pairing happened in the same second both times, which of them saves the time is unknown. In the third session the saved time was 2 s after the pairing, not the exact timestamp of a `0x64` as in the second.

The clock is corrected when the App connects, presumably by the App over Bluetooth. The Module then re-sends `0x05` stamped with the corrected time, so the Door Lock receives it. From a capture of the real Door Lock, where the `0x64` frames still carry the old time and the `0x05` that follows carries the new one:

```
TX  FF FF FF 48 0C 64 EA 07 02 14 14 22 03 00 01 00 00 B1               0x64  Stamped 2026-02-20 20:34:03
TX  FF FF FF 48 0C 64 EA 07 02 14 14 22 03 00 00 00 00 B0               0x64  Stamped 2026-02-20 20:34:03
      ~1 s later
TX  FF FF FF 48 0A 05 EA 07 06 16 08 0F 2E 11 01 73                     0x05  Stamped 2026-06-22 08:15:46
RX  FF 48 12 09 01 48 47 44 4C 30 30 30 30 30 30 58 58 58 00 00 00 63   0x09  Init response
TX  FF FF FF 48 0A 89 EA 07 06 16 08 0F 2F 11 01 F8                     0x89  Stamped 08:15:47, a fresh read
```

In other captures the `0x64` already carried the corrected time and the `0x05` followed it within 20 ms: with the emulator after a restart, and once with the real Door Lock, after a power cycle had left the clock 24 min behind (timestamps replaced with 2026-01-01 10:00:00, timing as captured):

```
TX  FF FF FF 48 0C 64 EA 07 01 01 0A 00 00 01 00 00 00 6E               0x64  App connected, stamped 2026-01-01 10:00:00
TX  FF FF FF 48 0A 05 EA 07 01 01 0A 00 00 11 01 1E                     0x05  16 ms later, stamped 10:00:00
RX  FF 48 12 09 01 48 47 44 4C 30 30 30 30 30 30 58 58 58 00 00 00 63   0x09  Init response
TX  FF FF FF 48 0A 89 EA 07 01 01 0A 00 00 11 01 A2                     0x89  Acknowledgement
```

A Door Lock must therefore accept the handshake at any time, not only after `0x0F`. When the App reconnected later in the same capture, twice, with the clock already correct, no `0x05` followed the `0x64`.

## Clock Request from the Door Lock

The Door Lock asks for the Module's clock with [`0x0A`](../../reference/0x0A). The Module answers with [`0x8A`](../../reference/0x8A), stamped with its clock, and no handshake follows. What the Door Lock does with the time is unknown.

In a 71 min capture of the real Door Lock, 13 requests arrived, and 11 of the 12 gaps between them were 303 s to 313 s, about 5 min 10 s. Two requests came while the App was not connected. The remaining gap, 627 s, spanned a power cycle of the Module. It is about two intervals from the previous request and about one interval (308 s) from the Module's restart, so whether that restart reset the schedule is unknown. After an earlier power cycle in the same capture, the first request came 65 s after the Module powered up.

From an earlier capture of the real Door Lock, during a visitor PIN unlock:

```
RX  FF 48 01 0A 0B                                                      0x0A  Clock request
TX  FF FF FF 48 0A 8A EA 07 06 17 11 15 0A 11 01 E4                     0x8A  Response, stamped 2026-06-23 17:21:10
```
