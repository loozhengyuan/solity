---
title: Pairing
weight: 2
---

The Module keeps its own pairing state, which it reports in byte 2 of [`0x83`](../../reference/0x83) every time the Door Lock sends [`0x03`](../../reference/0x03). The Door Lock clears the pairing with [`0x01`](../../reference/0x01), and the Module confirms a new pairing with [`0x06`](../../reference/0x06).

The flows on this page were run with the Door Lock emulated. When the real Door Lock sends `0x01` and `0x03` during pairing has not been captured. It does send `0x03` when its registration button is pressed and when it starts a [fingerprint enrolment](../credentials#fingerprints-and-rfid-cards).

## Checking the Pairing State

```
RX  FF 48 01 03 04                       0x03  Registration
TX  FF FF FF 48 02 83 01 86              0x83  Paired
```

`0x83` reports `0x00` while the Module is unpaired and `0x01` once it is paired.

## Unpairing

The Door Lock sends `0x01`, and the Module acknowledges it with [`0x81`](../../reference/0x81). From then on, `0x83` reports `0x00`:

```
RX  FF 48 01 01 02                       0x01  Clear pairing
TX  FF FF FF 48 01 81 82                 0x81  Acknowledgement
RX  FF 48 01 03 04                       0x03  Registration
TX  FF FF FF 48 02 83 00 85              0x83  Unpaired
```

If the App is connected, the Module drops the connection: in two runs, `0x64` reported the App as disconnected 0.2 s after the `0x01`. Within the next 1.4 s, the Module sent two more `0x64`: first one with byte 9 or byte 10 set to `0x01`, then one reporting the App disconnected. The App then showed "Please check the status of the lock and module and try it again".

Deleting the lock in the App does not unpair the Module. After a delete, `0x83` still reported `0x01`, and adding the lock to the App again failed with error `0x01` until the Door Lock sent `0x01`.

## Pairing

To pair, the App's "add lock" search must find the Module and connect to it shortly after the Door Lock has sent `0x03`. About 0.11 s after the App connects, the Module sends `0x06`, the Door Lock acknowledges it with [`0x86`](../../reference/0x86), and `0x83` reports `0x01` from then on:

```mermaid
sequenceDiagram
    participant A as App
    participant M as Module
    participant L as Door Lock
    L->>M: 0x01 Clear pairing
    M->>L: 0x81 Acknowledgement
    L->>M: 0x03 Registration
    M->>L: 0x83 Unpaired
    A->>M: Add lock, connect
    M-->>L: 0x64 App connected
    M->>L: 0x06 Paired
    L->>M: 0x86 Acknowledgement
    M->>A: Pairing succeeded
```

```
RX  FF 48 01 03 04                                         0x03  Registration, ~2 s before the App connected (the emulator sent one every 3 s)
TX  FF FF FF 48 02 83 00 85                                0x83  Unpaired
TX  FF FF FF 48 0C 64 EA 07 0B 1C 10 32 11 01 00 00 00 DC  0x64  App connected
TX  FF FF FF 48 01 06 07                                   0x06  Paired, 0.11 s later
RX  FF 48 01 86 87                                         0x86  Acknowledgement
RX  FF 48 01 03 04                                         0x03  Next 0x03 from the emulator, 3 s later
TX  FF FF FF 48 02 83 01 86                                0x83  Paired
```

About 2.5 s after pairing, `0x64` reported the App as disconnected, and 0.9 s to 5.5 s later it sent `0x64` with byte 10 set to `0x01`, after which the App was in use again (see [App Sessions](../app-sessions#connecting-and-disconnecting)). This happened in both runs.

The timing of `0x03` matters. Pairing succeeded when the latest `0x03` was about 2 s old when the App connected, and the App reported error `0x02` when it was 31 s old. Only the age of the latest `0x03` was varied, and the exact window has not been measured.

In one pairing where the Door Lock never sent `0x86`, the Module sent `0x06` three times, about 0.75 s apart, and the pairing still succeeded.

## App Errors

| App error                                                     | Cause observed                                                    |
| ------------------------------------------------------------- | ----------------------------------------------------------------- |
| `0x01`                                                        | The Module was still paired when the App tried to add the lock.   |
| `0x02`                                                        | The latest `0x03` was 31 s old when the App connected.            |
| "Please check the status of the lock and module and try it again" | The Door Lock unpaired the Module while the App was connected. |
