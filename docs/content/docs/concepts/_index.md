---
title: Concepts
weight: 1
---

The [Reference](../reference) documents each packet on its own. These pages describe the processes those packets make up: what happens on the wire when the lock starts, when the App connects, when someone unlocks the door, when a credential is added, and when the Module is paired.

## Parties

Three parties are involved, and only two of them share the UART link:

```mermaid
flowchart LR
    A[App] <-- BLE --> M[Module]
    M <-- UART --> L[Door Lock]
```

- The **App** runs on a phone and talks to the Module over Bluetooth. It never talks to the Door Lock directly.
- The **Module** is the BL-100 Bluetooth module inside the lock. It turns App actions into UART requests and passes the Door Lock's events back to the App.
- The **Door Lock** is the lock's main controller. It owns the bolt, the door sensor, the keypad, the fingerprint reader and the stored credentials.

## Kinds of Traffic

Every exchange on the UART link is one of three kinds:

| Kind         | Started by | Answered by                                                 | Examples                                                                                      |
| ------------ | ---------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Request      | Module     | A response from the Door Lock, `CMD \| 0x80`                | [`0x51`](../reference/0x51) status, [`0x21`](../reference/0x21) disarm                         |
| Event        | Door Lock  | An acknowledgement from the Module, `CMD \| 0x80`, no payload | [`0x53`](../reference/0x53) disarmed, [`0x63`](../reference/0x63) door state                    |
| Announcement | Module     | Nothing                                                     | [`0x0F`](../reference/0x0F) power up, [`0x64`](../reference/0x64) App connection               |

Most requests are made because of something done in the App, and most events because of something done at the door. Some exchanges do not fit this pattern:

- In the startup handshake, the Module's [`0x05`](../reference/0x05) is answered by [`0x09`](../reference/0x09) instead of `0x85`, and the Module acknowledges `0x09` with a timestamped [`0x89`](../reference/0x89).
- The Door Lock's [`0x0A`](../reference/0x0A) clock request is answered with a timestamped [`0x8A`](../reference/0x8A), and its [`0x03`](../reference/0x03) with an [`0x83`](../reference/0x83) that carries the pairing state.
- The Door Lock's [`0x01`](../reference/0x01) clears the Module's pairing and is acknowledged with [`0x81`](../reference/0x81). Its [`0x04`](../reference/0x04) reboots the Module and is not answered.
- The Module's [`0x06`](../reference/0x06) confirms a new pairing and is acknowledged by the Door Lock with [`0x86`](../reference/0x86).

## Where State Lives

| State                                                     | Held by   | Consequence                                                                            |
| --------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------- |
| Lock and door state, battery, credentials                 | Door Lock | The App reads it with requests and learns of changes through events.                   |
| Lock settings                                             | Door Lock | The App writes them, and reads the volume and double-lock mode back with `0x5A`.       |
| Pairing state and the wall clock                          | Module    | The Module stamps its frames with its own clock and keeps its pairing across reboots.  |
| Lock name, event history, App accounts                    | App       | Renaming or deleting the lock in the App sends nothing to the Door Lock.               |

## Conventions

The transcripts in these pages list one frame per line. `TX` is a frame sent by the Module, with SYNC `FF FF FF`, and `RX` is a frame sent by the Door Lock, with SYNC `FF`. Indented lines describe what happens between frames: lines starting with `→` give the effect of the frames above them, and `...` marks frames left out. Most transcripts are abridged, leaving out the status polls.

```
TX  FF FF FF 48 01 51 52                         0x51  Status request
RX  FF 48 0A D1 01 01 4F 03 03 00 00 00 01 33    0xD1  Status response
```

The flows described here have been reproduced against a real Module, with the Door Lock emulated and the App operated by hand, except where a page says otherwise. Transcripts say whether they come from a capture of the real Door Lock or from the emulator.
