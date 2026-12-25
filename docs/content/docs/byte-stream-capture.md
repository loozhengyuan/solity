---
title: Byte Stream Capture Format
weight: 3
---

BSC/1. A text format for timestamped bytes exchanged between named sources on any byte-oriented link.

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## Scope

Suited to links that carry unframed bytes: UART, RS-232, RS-485, SPI (one source per data line), USB CDC, sockets, pipes and pseudo-terminals. Not suited to packet-oriented links such as CAN, Ethernet or USB, to links that acknowledge each byte such as I2C, or to bit-level signal capture.

## File

- UTF-8 text without a byte order mark, one record per line. Only comments may contain non-ASCII characters.
- Lines end in LF. Readers MUST also accept CRLF.
- The file extension SHOULD be `.bsc`.
- Files are append-only. A final line without a line ending is incomplete, and readers MUST ignore it.
- `#` starts a comment that runs to the end of the line. Readers MUST ignore comments and blank lines.
- The first line SHOULD be the signature `# BSC/1`. Readers MAY reject a file whose signature names another version. The version changes only when a reader of the previous version would reject or misread files of the new one.

```text
# BSC/1
# UART 115200 8N1, A = host, B = modem
0.000000 A 41 54 0D  # "AT\r"
0.004210 B 0D 0A 4F 4B 0D 0A
2.104512 B 00!F
5.000000 * note button-press
```

## Grammar

[ABNF](https://www.rfc-editor.org/rfc/rfc5234).

```abnf
file    = *(line eol)
line    = [ws] [record [ws [comment]] / comment]
record  = time ws (source ws bytes / "*" ws event)
time    = 1*10DIGIT ["." 1*9DIGIT]
source  = 1*(ALPHA / DIGIT / "-" / "_")
bytes   = byte *(ws byte)
byte    = 2HEXDIG ["!" 1*%x41-5A]
event   = word *(ws word)
word    = 1*(%x21-22 / %x24-7E)
comment = "#" *(WSP / VCHAR / %x80-FF)
ws      = 1*WSP
eol     = LF / CR LF
```

Hex digits are case-insensitive. Source names are case-sensitive.

Readers MUST reject a malformed record and report its line number. Readers MUST accept unknown flag letters and event words.

Writers SHOULD separate fields with a single space, write no leading or trailing whitespace, write hex in uppercase, write flags in alphabetical order without repeats, and use the same number of decimals in every `time`.

## Records

| Field | Meaning |
|---|---|
| `time` | Seconds from an origin at or before the first record, normally the capture start. MUST NOT decrease in file order |
| `source` | Who transmitted the bytes: an endpoint, a wire, a direction or a channel |
| `byte` | One byte, optionally followed by flag letters that mark a receive condition or a ninth data bit. Flag meanings depend on the link |
| `event` | A timestamped annotation, not data. Its words are not interpreted by this specification and cannot contain `#` |

### Time

`time` SHOULD mark the start bit of the record's first byte. A writer that has only a later point, such as when a read returned or when the record's last byte arrived, writes that point and states which in a comment.

A writer whose source has more than 9 decimals MUST round to nearest, ties to even. A writer whose source has negative or trigger-relative times subtracts a constant so that the earliest time is 0, and states the constant in a comment.

### Grouping

A record holds bytes from one source, in the order received. A writer MUST start a new record for a source when the difference between the timestamps of two consecutive bytes (or reads) from that source exceeds its split threshold, and MAY split a record at any other byte. A record is not a protocol frame: it MAY hold several frames, part of a frame, or stray bytes. A record boundary does not imply an idle gap.

Records from different sources MAY overlap in time. Byte order across sources is defined only between records that do not overlap. A reader recovers a source's byte stream by concatenating that source's records in file order.

## Conventions

Informative.

Writers SHOULD follow the signature with comments that state:

- the link and its settings
- what each `source` is, and whether it is real, emulated or synthetic
- the time source, its accuracy, and the point a timestamp marks
- the split threshold

Writers SHOULD use a monotonic clock, compute times in integer units rather than binary floating point, write no more decimals than the clock resolves, and keep records to 64 bytes or fewer.

| Link | Flag | Meaning |
|---|---|---|
| UART | `A` | Ninth data bit is 1 (9-bit words, for example multidrop address bytes) |
| UART | `B` | Break. Written as one `00!B` per break condition, however long, without `F` |
| UART | `F` | Framing error |
| UART | `P` | Parity error |
| Any | `O` | Data was lost before this byte |

| Time source | Split threshold |
|---|---|
| Logic analyzer, peripheral timestamps | About two character times |
| Host serial adapter | Above the adapter's delivery latency, such as its latency timer (for example 5 ms) |

SPI: write chip-select edges as `cs assert` and `cs release` events, adding a word to name the line when there are several, and write 16-bit or 32-bit words as bytes in wire order.

Suggested events: `note <slug>` for an operator action, `trigger` for a trigger point, and `capture start`, `capture stop`, `capture alive` and `capture reopen` for capture tool state.

## Conversion

Informative. To CSV (`time,source,payload`):

```sh
awk '{ sub(/\r$/, "") } /^[ \t]*(#|$)/ { next } { sub(/[ \t]+#.*/, ""); t = $1; s = $2; $1 = $2 = ""; sub(/^ +/, ""); print t "," s "," $0 }' capture.bsc
```

To pcapng, mapping source `A` to outbound and `B` to inbound, and dropping flags (text2pcap regex mode needs a file, not a pipe):

```sh
sed -E 's/\r$//; /^[ \t]*(#|$)/d; s/[ \t]+#.*//; s/[ \t]+/ /g; s/^ //; s/ $//; / \* /d; s/![A-Z]+//g; s/^([0-9.]+) A /\1 > /; s/^([0-9.]+) B /\1 < /' capture.bsc > capture.txt
text2pcap -q -b 16 -t '%s.%f' -r '^(?<time>[0-9.]+) (?<dir>[<>]) (?<data>[0-9A-Fa-f ]+)$' capture.txt capture.pcapng
```
