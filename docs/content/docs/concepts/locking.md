---
title: Locking & Unlocking
weight: 4
---

The bolt can be moved from the App or at the door. Either way, the Door Lock reports the result with an event: [`0x53`](../../reference/0x53) when it disarms (unlocks) and [`0x54`](../../reference/0x54) when it arms (locks). The door sensor is reported separately with [`0x63`](../../reference/0x63).

## Unlocking from the App

The Module sends [`0x21`](../../reference/0x21), and the Door Lock answers with [`0xA1`](../../reference/0xA1). Once the bolt has moved, the Door Lock emits `0x53` with source `0x07` (App), about 1 s after the request:

```mermaid
sequenceDiagram
    participant A as App
    participant M as Module
    participant L as Door Lock
    A->>M: Unlock
    M->>L: 0x21 Disarm request
    L->>M: 0xA1 Status 0x00
    Note over L: Bolt retracts
    L->>M: 0x53 Disarmed, source 0x07
    M->>L: 0xD3 Acknowledgement
    M->>A: Unlocked
```

From a capture of the real Door Lock:

```
TX  FF FF FF 48 04 21 00 00 07 2C        0x21  Disarm request
RX  FF 48 02 A1 00 A3                    0xA1  Status 0x00 (success)
TX  FF FF FF 48 01 51 52                 0x51  Status request
RX  FF 48 0A D1 00 01 4F 03 03 00 00 00 01 32    0xD1  Disarmed
RX  FF 48 04 53 07 00 4F AD              0x53  Disarmed, source 0x07 (App), 1.04 s after the request
TX  FF FF FF 48 01 D3 D4                 0xD3  Acknowledgement
```

In five later trials with the real Door Lock, the `0xA1` came 9 ms to 11 ms after the request and the `0x53` 1.04 s to 1.07 s after it.

The App confirms the unlock only when the `0x53` arrives. A status poll showing the lock disarmed is not enough: in one trial without the `0x53`, the App waited and then reported that the unlock failed. When `0xA1` reports `0x01` instead of `0x00`, the App reports "Failed to set door lock.".

## Locking from the App

Locking is the same exchange with [`0x22`](../../reference/0x22), which has no payload, [`0xA2`](../../reference/0xA2), and the `0x54` event, which arrived 0.9 s after the request. This capture of the real Door Lock was taken with auto-relock disabled:

```
TX  FF FF FF 48 01 22 23                 0x22  Arm request
RX  FF 48 02 A2 00 A4                    0xA2  Status 0x00
      ... status poll ...
RX  FF 48 01 54 55                       0x54  Armed, 0.9 s after the request
TX  FF FF FF 48 01 D4 D5                 0xD4  Acknowledgement
```

As with unlocking, the App waits for the `0x54`. In one trial without it, the App had not confirmed the lock 38 s later.

With the door open, the real Door Lock refused to arm: `0xA2` reported `0x01`, no `0x54` followed, and the App reported "Failed to set lock" (twice). The App only offers to lock when the lock is disarmed and to unlock when it is armed, so an arm request while armed, or a disarm request while disarmed, could not be tested.

```
RX  FF 48 02 63 00 65                    0x63  Door opened
TX  FF FF FF 48 01 E3 E4                 0xE3  Acknowledgement
      ~4 s later
TX  FF FF FF 48 01 22 23                 0x22  Arm request
RX  FF 48 02 A2 01 A5                    0xA2  Status 0x01 (refused)
```

## Unlocking at the Door

Unlocks at the door produce no request. The Door Lock emits `0x53` on its own, and byte 2 identifies how the door was unlocked:

| Byte 2 | Source      | Byte 3                 | App history                                |
| ------ | ----------- | ---------------------- | ------------------------------------------ |
| `0x01` | User PIN    | Number of the PIN      | "Unlocked with 3 password"                 |
| `0x03` | Visitor OTP | Not displayed          | "Door lock is opened by OTP"               |
| `0x05` | RFID card   | Number of the card     | Not checked                                |
| `0x08` | Fingerprint | Number of the finger   | "Door has been unlocked with 7 fingerprint" |
| `0x0A` | Visitor PIN | Number of the PIN      | "Unlocked with 3 guest password"           |
| `0x20` | Inside      | Changes the wording    | "Door lock opened from inside" for `0x04`, "Door opened from inside" for `0x01` and `0x02`. `0x00` has also been seen, wording not recorded |

The App labels an App unlock (`0x07`) as "Unlocked remotely". Byte 4 varies between unlocks and may be a battery reading (see [`0x53`](../../reference/0x53)).

A PIN unlock from a capture of the real Door Lock, followed by the door being used and the lock re-arming on its own. In every capture of an unlock at the door, the `0x54` followed the door closing by 2.7 s to 3.0 s:

```
RX  FF 48 04 53 01 02 45 9F              0x53  Disarmed with user PIN 2
TX  FF FF FF 48 01 D3 D4                 0xD3  Acknowledgement
RX  FF 48 02 63 00 65                    0x63  Door opened
TX  FF FF FF 48 01 E3 E4                 0xE3  Acknowledgement
RX  FF 48 02 63 01 66                    0x63  Door closed
TX  FF FF FF 48 01 E3 E4                 0xE3  Acknowledgement
RX  FF 48 01 54 55                       0x54  Armed, with no request
TX  FF FF FF 48 01 D4 D5                 0xD4  Acknowledgement
```

When the door was opened from inside, the Door Lock reported the door opening first and the disarm 27 ms later:

```
RX  FF 48 02 63 00 65                    0x63  Door opened
TX  FF FF FF 48 01 E3 E4                 0xE3  Acknowledgement
RX  FF 48 04 53 20 02 43 BC              0x53  Disarmed from inside
TX  FF FF FF 48 01 D3 D4                 0xD3  Acknowledgement
```

In a later capture, opening the door with the inside handle while the lock was armed gave the same order, 29 ms apart both times, with byte 3 set to `0x00`:

```
RX  FF 48 02 63 00 65                    0x63  Door opened
TX  FF FF FF 48 01 E3 E4                 0xE3  Acknowledgement
RX  FF 48 04 53 20 00 4C C3              0x53  Disarmed from inside, 29 ms later
TX  FF FF FF 48 01 D3 D4                 0xD3  Acknowledgement
```

## Re-Arming

The Door Lock re-arms on its own and reports it with a `0x54` that no request preceded. In a capture of the real Door Lock:

- All 17 door closings were followed by a `0x54` 2.79 s to 2.91 s later.
- After an App unlock with the door left shut, the `0x54` came 7.9 s and 8.0 s after the `0x53` (twice).
- While the door stayed open, the lock did not re-arm. The door was left open for 2 min after an App unlock and for 4 min after an inside opening, and each time the `0x54` came only after it closed.

In an earlier capture taken with auto-relock disabled, no `0x54` followed the door closing. The lock armed only when the App sent `0x22` about 5 s later.

## Door Sensor

The door sensor is independent of the bolt. [`0x63`](../../reference/0x63) reports `0x00` when the door opens and `0x01` when it closes, and the same state appears in byte 3 of [`0xD1`](../../reference/0xD1). In one capture, every opening from inside produced a `0x53` with source `0x20`, even though the lock had not re-armed since the previous one, so a `0x53` does not always mean that the lock state changed. In a later capture, opening the door from inside after an App unlock produced only the `0x63` (twice).

## Jams

No jam event has been observed. In the single capture of a jammed bolt, the only frames were `0x63 01` (door closed) and, 14 s later, a normal `0x54`.
