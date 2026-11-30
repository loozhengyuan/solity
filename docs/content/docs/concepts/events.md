---
title: Events & Alerts
weight: 5
---

The App builds its event history from the events the Door Lock emits. The Module acknowledges each one immediately with an empty frame carrying the event's command ID with the high bit set. Events that arrive while the App is disconnected still reach its history: a user PIN unlock made with the App closed was acknowledged as usual and appeared in the App's history once it reconnected (seen once).

## Acknowledgements

| Event                           | Meaning                                          | Acknowledgement                 |
| ------------------------------- | ------------------------------------------------ | ------------------------------- |
| [`0x53`](../../reference/0x53)   | Disarmed (see [Locking & Unlocking](../locking)) | [`0xD3`](../../reference/0xD3)   |
| [`0x54`](../../reference/0x54)   | Armed                                            | [`0xD4`](../../reference/0xD4)   |
| [`0x55`](../../reference/0x55)   | Alert                                            | [`0xD5`](../../reference/0xD5)   |
| [`0x58`](../../reference/0x58)   | Fingerprint or RFID card enrolled                | [`0xD8`](../../reference/0xD8)   |
| [`0x63`](../../reference/0x63)   | Door opened or closed                            | [`0xE3`](../../reference/0xE3)   |

The Module acknowledges these whatever their payload, as long as the frame is within the [`LEN` limit](../../reference/#framing-rules), and in captures of the real Door Lock the acknowledgement started about 1 ms after the end of the event. It does not check whether the event makes sense: several disarms in a row are all acknowledged. The other frames the Door Lock can send ([`0x01`](../../reference/0x01), [`0x03`](../../reference/0x03), [`0x04`](../../reference/0x04), [`0x09`](../../reference/0x09) and [`0x0A`](../../reference/0x0A)) are covered in [Startup & Clock](../startup) and [Pairing](../pairing).

## Alerts

[`0x55`](../../reference/0x55) carries a single alert code. The App records each known code in its history:

| Code   | App history                                 |
| ------ | ------------------------------------------- |
| `0x01` | Door lock is not locked                     |
| `0x02` | Battery is low, please charge all batteries |
| `0x03` | Intrusion alarm! (see below)                |
| `0x04` | Fire alarm!                                 |
| `0x06` | Door lock initialized                       |
| `0x07` | Door is open                                |
| `0x08` | 112 function executed                       |
| `0x09` | Wrong password                              |

The App records nothing for `0x00`, `0x05`, `0x0A`-`0x10` and `0xFF`.

In one capture of the real Door Lock, codes refused at the keypad produced alert `0x09`: wrong codes, an OTP that had been replaced, used or was not yet valid, and a visitor PIN entered on a day it was not valid for (see [Credentials](../credentials)). A deleted RFID card was refused with no frame at all.

An earlier capture showed alert `0x09` about 16 s after a visitor OTP unlock, presumably when the used OTP was entered again.

Once, after five wrong codes in a row, the fifth alert `0x09` was followed 10 ms later by alert `0x03`. The App recorded it as "Alarm went off due to wrong password entered for 5 consecutive times", not as "Intrusion alarm!", the label the App gave alert `0x03` from the emulator. The lock's manual says the lock stops working and sounds an alarm for 1 min, but a fingerprint unlocked the door 8.6 s after alert `0x03`. From that capture:

```
RX  FF 48 02 55 09 60                    0x55  Alert 0x09, fifth wrong code
TX  FF FF FF 48 01 D5 D6                 0xD5  Acknowledgement
RX  FF 48 02 55 03 5A                    0x55  Alert 0x03, 10 ms after the fifth alert 0x09
TX  FF FF FF 48 01 D5 D6                 0xD5  Acknowledgement
      ~8.6 s later
RX  FF 48 04 53 08 0C 4F BA              0x53  Disarmed with fingerprint 12
```

The other alerts have not been seen from the real Door Lock. Leaving the door open for 4 min 22 s produced no `0x07` (door is open).

## Other History Entries

| Event                             | App history                     |
| --------------------------------- | ------------------------------- |
| `0x54`                            | "It is locked"                  |
| `0x58` with bytes 2-3 set to `08 05` | "5 fingerprint registered"   |
| `0x63`                            | No entry                        |
| `0x53`                            | See [Locking & Unlocking](../locking#unlocking-at-the-door) |
