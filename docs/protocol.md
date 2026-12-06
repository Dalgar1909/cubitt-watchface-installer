# Protocol notes

Observed on a Cubitt AURA Pro (Creek-based firmware). Everything below comes from BLE traffic analysis and is what `index.html` implements.

## Transport

| Item | Value |
|---|---|
| GATT service | `0x0FF0` |
| Write characteristic | `00000001-0000-1000-8000-00805f9b34fb` |
| Notify characteristic | `00000002-0000-1000-8000-00805f9b34fb` |

## Command frames (inquiries)

Requests and responses share one framing:

- Byte 0: `C1` (start), `C2` (middle) or `C3` (end) when a message spans several notifications.
- Byte 1: message id (bit 7 set on responses).
- Bytes 4–5: command pair, echoed in the response.
- Bytes 6–9: little-endian length (total length = value + 2).
- Byte 10: status (`0` = OK) in responses.
- Payload: protobuf (varint and length-delimited fields only).
- Last 2 bytes: CRC-16/CCITT-FALSE (poly `0x1021`, init `0xFFFF`) over the rest of the frame.

Three inquiries are used: device info, installed faces/storage, and transfer MTU.

## Face upload

| Step | Opcode | Content |
|---|---|---|
| Start | `D1` | total size (twice, LE u32), flag, file name + `\0` |
| Data | `D2` | chunk of ≤ 180 bytes (or MTU − 5) |
| End | `D4` | running CRC-16 of the whole file |

Every `D2` is acknowledged with the new offset and the running CRC-16; the tool stops on any mismatch. After `D4` the face list is queried again to confirm the install.

## `.bin` container

| Offset | Size | Field |
|---|---|---|
| 0 | 30 | face name, ASCII, `\0`-padded |
| 30 | 4 | magic `0x5AA54321` (LE) |
| 37 | 2 | number of resources (LE) |
| 39 | 1 | compression type (`4` = LZ4) |
| 40 | 4 | CRC-32 of everything from offset 44 |
| 44 | 38 × n | resource index |

The installer rejects files whose magic, compression type, index bounds or CRC-32 do not match.
